# Linux 内存管理上手实验

这份文档适合配合速查表一起读。速查表告诉你“字段是什么意思”，实验手册带你亲手看到这些字段如何变化。

建议环境：

- Linux 物理机、虚拟机、云服务器或 WSL2。
- 普通用户即可完成大多数实验。
- 不要在生产机器上做压力实验。

## 0. 实验前先认识机器

先记录系统基本信息：

```bash
uname -a
getconf PAGE_SIZE
free -h
cat /proc/meminfo | head -n 20
```

你要观察：

| 命令 | 重点 |
| --- | --- |
| `uname -a` | 内核版本和架构 |
| `getconf PAGE_SIZE` | 页大小，常见 4096 字节 |
| `free -h` | `total`、`used`、`free`、`buff/cache`、`available` |
| `/proc/meminfo` | `MemTotal`、`MemFree`、`MemAvailable`、`Cached` |

新手第一条经验：判断系统还能不能跑新程序，优先看 `MemAvailable`，不要只看 `MemFree`。

## 1. 看懂 `free -h`

执行：

```bash
free -h
```

典型输出类似：

```text
               total        used        free      shared  buff/cache   available
Mem:            15Gi       3.1Gi       1.2Gi       300Mi        11Gi        12Gi
Swap:          4.0Gi          0B       4.0Gi
```

字段解释：

| 字段 | 含义 |
| --- | --- |
| `total` | 总物理内存 |
| `used` | 已使用内存，包含一些内核和应用占用 |
| `free` | 完全空闲内存 |
| `shared` | 共享内存、tmpfs 等 |
| `buff/cache` | buffer、page cache、可回收 slab 等 |
| `available` | 系统估算的可用内存 |

判断思路：

| 现象 | 解释 |
| --- | --- |
| `free` 很低，`available` 很高 | 大概率正常，Linux 把空闲内存用于缓存 |
| `available` 很低，swap 开始增加 | 需要警惕内存压力 |
| `buff/cache` 很高 | 通常是文件缓存，不等于泄漏 |

## 2. 观察 page cache

page cache 是 Linux 用内存缓存文件内容。读文件越多，`Cached` 可能越高。

先看缓存：

```bash
grep -E '^(MemAvailable|MemFree|Cached|Buffers|SReclaimable):' /proc/meminfo
```

读一个较大的文件：

```bash
ls -lh /var/log 2>/dev/null
sudo find /usr -type f -size +20M 2>/dev/null | head
```

选择一个存在的大文件，连续读两次：

```bash
time cat /path/to/big-file >/dev/null
time cat /path/to/big-file >/dev/null
```

再次看：

```bash
grep -E '^(MemAvailable|MemFree|Cached|Buffers|SReclaimable):' /proc/meminfo
```

你可能看到：

| 字段 | 可能变化 |
| --- | --- |
| `Cached` | 变高 |
| `MemFree` | 变低 |
| `MemAvailable` | 不一定明显下降，因为缓存可回收 |

注意：不要为了“清理内存”养成频繁执行 `drop_caches` 的习惯。它主要用于测试和排查，会破坏缓存，让系统短时间更慢。

## 3. 观察一个进程的 VIRT、RSS、PSS

启动一个睡眠进程：

```bash
sleep 600 &
pid=$!
echo $pid
```

查看它的概要：

```bash
cat /proc/$pid/status | grep -E '^(VmPeak|VmSize|VmRSS|RssAnon|RssFile|RssShmem|VmData|VmStk|VmExe|VmLib|VmPTE|VmSwap):'
```

查看映射：

```bash
cat /proc/$pid/maps | head
```

查看汇总：

```bash
cat /proc/$pid/smaps_rollup 2>/dev/null | grep -E '^(Rss|Pss|Shared_Clean|Shared_Dirty|Private_Clean|Private_Dirty|Swap):'
```

你要记住：

| 字段 | 新手解释 |
| --- | --- |
| `VmSize` | 进程虚拟地址空间大小，不等于真实占 RAM |
| `VmRSS` | 当前驻留内存，类似 `top` 的 `RES` |
| `Pss` | 共享页按比例分摊后的占用，更适合比较进程 |
| `Private_Dirty` | 进程私有且写脏的内存，通常更接近“杀掉后能释放多少” |

清理实验进程：

```bash
kill $pid
```

## 4. 对比“申请虚拟内存”和“真正使用内存”

这个实验帮助你理解：`mmap` 申请了虚拟地址空间，不代表立刻占用物理内存。

先运行一个只映射、不触碰页面的程序：

```bash
python3 - <<'PY'
import mmap
import os
import time

size = 512 * 1024 * 1024
area = mmap.mmap(-1, size)
print(os.getpid())
time.sleep(60)
PY
```

另开一个终端，把打印出来的 pid 记为 `$pid`：

```bash
cat /proc/$pid/status | grep -E '^(VmSize|VmRSS|RssAnon|VmData|VmSwap):'
```

你可能看到 `VmSize` 增加明显，但 `VmRSS` 不大。

再运行一个逐页写入的程序：

```bash
python3 - <<'PY'
import mmap
import os
import time

size = 512 * 1024 * 1024
area = mmap.mmap(-1, size)
for offset in range(0, size, 4096):
    area[offset] = 1
print(os.getpid())
time.sleep(60)
PY
```

再次查看：

```bash
cat /proc/$pid/status | grep -E '^(VmSize|VmRSS|RssAnon|VmData|VmSwap):'
```

这次你会看到 `VmRSS` 明显上升。

结论：

| 行为 | 变化 |
| --- | --- |
| 只 `mmap` | 虚拟空间变大 |
| 逐页写入 | 触发缺页，分配物理页，RSS 变大 |

## 5. 观察 minor fault 和 major fault

缺页不一定是坏事。Linux 经常通过缺页来按需分配内存。

执行：

```bash
/usr/bin/time -v python3 - <<'PY'
data = bytearray(256 * 1024 * 1024)
for i in range(0, len(data), 4096):
    data[i] = 1
PY
```

重点看输出中的：

| 字段 | 含义 |
| --- | --- |
| `Minor page faults` | minor fault，不需要磁盘 I/O |
| `Major page faults` | major fault，需要磁盘 I/O，通常更慢 |
| `Maximum resident set size` | 峰值 RSS |

通常这个实验会产生大量 minor fault，因为每个新页第一次写入时才真正分配。

## 6. 观察 swap 是否真的造成压力

先看 swap 概况：

```bash
free -h
cat /proc/meminfo | grep -E '^(SwapTotal|SwapFree|SwapCached):'
```

再观察实时换入换出：

```bash
vmstat 1
```

重点看：

| 字段 | 含义 |
| --- | --- |
| `si` | swap in，每秒从 swap 换入 |
| `so` | swap out，每秒换出到 swap |
| `wa` | I/O wait |

判断：

| 现象 | 解释 |
| --- | --- |
| swap 用了一点，但 `si/so` 长期为 0 | 不一定有问题 |
| `si/so` 持续较高，系统变慢 | 可能 swap 抖动 |
| `wa` 高，major fault 高 | 存储 I/O 可能拖慢程序 |

## 7. 观察内存回收

看 `/proc/vmstat` 的关键字段：

```bash
grep -E '^(pgscan|pgsteal|pswpin|pswpout|pgfault|pgmajfault|oom_kill)' /proc/vmstat
```

间隔几秒再看一次。更推荐：

```bash
watch -n 1 "grep -E '^(pgscan|pgsteal|pswpin|pswpout|pgfault|pgmajfault|oom_kill)' /proc/vmstat"
```

解释：

| 字段前缀 | 含义 |
| --- | --- |
| `pgscan_kswapd` | 后台回收线程扫描 |
| `pgscan_direct` | 应用进程在分配路径上被迫回收 |
| `pgsteal_*` | 成功回收页面 |
| `pgmajfault` | 需要 I/O 的缺页 |
| `oom_kill` | OOM kill 次数 |

新手经验：`pgscan_direct` 持续增加，比 `pgscan_kswapd` 更值得紧张，因为它说明应用线程自己被拖进回收路径。

## 8. 看 cgroup v2 内存限制

如果你在容器或 systemd 服务里，整机内存不等于你能用的内存。先看当前 cgroup：

```bash
cat /proc/self/cgroup
```

在 cgroup v2 系统上，尝试：

```bash
cat /sys/fs/cgroup/memory.current 2>/dev/null
cat /sys/fs/cgroup/memory.max 2>/dev/null
cat /sys/fs/cgroup/memory.events 2>/dev/null
cat /sys/fs/cgroup/memory.stat 2>/dev/null | head -n 30
```

重点：

| 字段 | 含义 |
| --- | --- |
| `memory.current` | 当前 cgroup 占用 |
| `memory.max` | 硬上限，`max` 表示无限制 |
| `memory.events high` | 触发过 `memory.high` 节流 |
| `memory.events oom` | cgroup 内发生过 OOM |
| `memory.events oom_kill` | cgroup 内杀过进程 |

容器排查时，一个常见误区是只看宿主机 `free -h`。容器会被 cgroup 限制，可能宿主机还有内存，但容器已经 OOM。

## 9. 一套排查流程

当你怀疑“内存有问题”时，按这个顺序看：

1. 整机是否缺内存：

```bash
free -h
grep -E '^(MemAvailable|SwapTotal|SwapFree|Cached|Slab|SReclaimable|SUnreclaim|Committed_AS|CommitLimit):' /proc/meminfo
```

2. 是否有 swap 抖动：

```bash
vmstat 1
```

3. 哪些进程占用大：

```bash
ps aux --sort=-rss | head
```

4. 单个进程真实占用：

```bash
pid=<pid>
cat /proc/$pid/smaps_rollup 2>/dev/null
cat /proc/$pid/status | grep -E '^(VmSize|VmRSS|RssAnon|RssFile|RssShmem|VmSwap|Threads):'
```

5. 是否发生 OOM：

```bash
dmesg -T | grep -i -E 'out of memory|oom|killed process'
```

6. 如果是容器：

```bash
cat /sys/fs/cgroup/memory.current 2>/dev/null
cat /sys/fs/cgroup/memory.max 2>/dev/null
cat /sys/fs/cgroup/memory.events 2>/dev/null
```

## 10. 练习题

你可以按顺序完成：

| 练习 | 目标 |
| --- | --- |
| 记录一次 `free -h`，解释每列 | 分清 free、cache、available |
| 找一个进程，解释 `VmSize` 和 `VmRSS` | 分清虚拟内存和物理驻留 |
| 用 `smaps_rollup` 找出 `Pss` | 理解共享页分摊 |
| 运行 mmap 实验 | 理解按需分配 |
| 用 `/usr/bin/time -v` 观察 minor fault | 理解缺页不一定是错误 |
| 用 `vmstat 1` 观察 swap | 判断是否换页抖动 |
| 看一次 `memory.events` | 理解容器内存限制 |

