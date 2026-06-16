# Linux 内存管理字段与接口速查表

面向零基础学习者。目标不是一次背完所有字段，而是先建立“看到字段能判断它属于哪一类、代表什么现象、应该用什么命令继续查”的能力。

> 说明：Linux 内存字段会随内核版本、CPU 架构、内核配置、容器环境变化。本文按常见 Linux 5.x/6.x 系统整理，具体机器以 `man proc_meminfo`、`man proc_pid_smaps` 和 `/proc` 实际输出为准。

配套文档：

| 文档 | 用途 |
| --- | --- |
| [Linux 内存管理上手实验](linux-memory-hands-on-labs.md) | 跟着命令亲手观察字段变化 |
| [Linux 内存管理新手词典](linux-memory-glossary.md) | 遇到陌生术语时快速回查 |

## 1. 新手地图

Linux 内存管理可以先分成 7 层理解：

| 层次 | 你要记住的词 | 解决的问题 |
| --- | --- | --- |
| 硬件层 | RAM、MMU、TLB、cache line、NUMA | CPU 怎么访问内存，地址转换快不快 |
| 地址层 | 虚拟地址、物理地址、页表、PTE、PFN | 每个进程看到独立地址空间，最终映射到物理内存 |
| 分配层 | page、buddy、slab/slub、vmalloc | 内核和进程如何申请不同粒度的内存 |
| 进程层 | VMA、heap、stack、mmap、RSS、PSS | 一个进程的内存区域怎么组织、到底用了多少 |
| 文件缓存层 | page cache、buffer、dirty、writeback | 文件读写为什么会占内存，什么时候写回磁盘 |
| 回收层 | LRU、reclaim、swap、OOM、compaction | 内存不够时，系统先丢谁、换谁、杀谁 |
| 隔离层 | cgroup、namespace、memory.max | 容器或服务如何限制和统计内存 |

## 2. 先分清几组容易混的概念

| 概念 | 含义 | 新手判断方式 |
| --- | --- | --- |
| 虚拟内存 | 进程看到的地址空间，不等于真实占用 RAM | `VIRT` 很大不一定有问题 |
| 物理内存 | 真实 RAM 页面 | 通常通过 RSS、MemAvailable、page cache 判断压力 |
| 页 `page` | Linux 管内存的基本单位，常见 4 KiB | `getconf PAGE_SIZE` 可查看 |
| 页框 `page frame` | 物理内存里的一个页槽位 | PFN 表示 page frame number |
| 页表 `page table` | 虚拟地址到物理页框的映射表 | 进程越多、映射越碎，页表本身也占内存 |
| PTE | page table entry，页表项 | 记录 present、writable、dirty 等标志 |
| VMA | virtual memory area，进程连续虚拟内存区域 | `/proc/<pid>/maps` 每一行基本就是一个 VMA |
| RSS | resident set size，进程当前驻留在 RAM 的页面量 | 常见进程占用指标，但会重复计算共享页 |
| PSS | proportional set size，按比例分摊共享页后的占用 | 多进程共享库场景比 RSS 更公平 |
| USS | unique set size，进程独占内存 | Linux `/proc` 不总是直接给，需要工具计算 |
| page cache | Linux 用空闲内存缓存文件内容 | `Cached` 高通常不是坏事 |
| buffer | 块设备元数据、块 I/O 缓冲相关内存 | 老系统上更常见，新系统常并入缓存理解 |
| swap | 把匿名页换出到磁盘或压缩设备 | 有 swap 使用不一定坏，频繁换入换出才危险 |
| OOM | out of memory，内存不足后的杀进程机制 | 看 `dmesg`、`oom_score`、cgroup 事件 |

## 3. 推荐先会用的命令

| 目标 | 命令 | 重点看 |
| --- | --- | --- |
| 看整机内存概览 | `free -h` | `available`、`buff/cache`、`swap` |
| 看完整整机字段 | `cat /proc/meminfo` | MemAvailable、Cached、Slab、Committed_AS |
| 看内存事件计数 | `cat /proc/vmstat` | pgfault、pgmajfault、pswpin、pswpout |
| 看进程内存概要 | `cat /proc/<pid>/status` | VmRSS、VmSize、RssAnon、RssFile |
| 看进程映射 | `cat /proc/<pid>/maps` | 地址范围、权限、文件映射 |
| 看进程详细占用 | `cat /proc/<pid>/smaps` | Rss、Pss、Private_Dirty、Swap |
| 看进程汇总占用 | `cat /proc/<pid>/smaps_rollup` | Pss、Rss、Private/Shared |
| 看 top 风格 | `top` 或 `htop` | VIRT、RES、SHR、%MEM |
| 看 NUMA 分布 | `numastat -p <pid>` | 各 NUMA 节点内存是否偏斜 |
| 看 slab 缓存 | `slabtop` | dentry、inode_cache 等是否异常 |

## 4. `/proc/meminfo` 整机内存字段

这是最重要的一张表。你可以把它理解成“整台机器的内存资产负债表”。

### 4.1 总量、可用量、缓存

| 字段 | 含义 | 怎么理解 |
| --- | --- | --- |
| `MemTotal` | 系统可用物理内存总量 | 不等于内存条标称容量，内核/硬件保留区会扣掉 |
| `MemFree` | 完全空闲、未被使用的内存 | Linux 会尽量用空闲内存做缓存，所以低不一定坏 |
| `MemAvailable` | 估算“无需明显 swap 就能分配给新程序”的内存 | 比 `MemFree` 更适合作为是否缺内存的判断 |
| `Buffers` | 块设备缓冲相关内存 | 通常不是应用私有占用，可回收 |
| `Cached` | page cache 中缓存的文件页，不含 `SwapCached` | 高通常说明文件缓存多，不等于内存泄漏 |
| `SwapCached` | 曾经被换出，后来又换回 RAM，但 swap 中仍有副本的页 | swap 活跃时可能升高 |

### 4.2 活跃、非活跃、可回收

| 字段 | 含义 | 怎么理解 |
| --- | --- | --- |
| `Active` | 最近使用过、不太适合马上回收的页 | 包括匿名页和文件页 |
| `Inactive` | 较久没使用、优先考虑回收的页 | 系统回收内存时会重点扫描 |
| `Active(anon)` | 活跃匿名页，比如 heap、stack | 通常属于进程运行数据 |
| `Inactive(anon)` | 非活跃匿名页 | 内存压力下可能被 swap |
| `Active(file)` | 活跃文件页，比如 page cache、mmap 文件 | 可通过丢弃缓存或写回回收 |
| `Inactive(file)` | 非活跃文件页 | 通常是比较容易回收的一类 |
| `Unevictable` | 不允许回收的页 | 可能来自 `mlock()`、驱动、特殊内核用途 |
| `Mlocked` | 被 `mlock()` 锁住的页 | 程序要求常驻内存，不能 swap |

### 4.3 匿名页、文件映射、共享内存

| 字段 | 含义 | 怎么理解 |
| --- | --- | --- |
| `AnonPages` | 匿名页总量 | 进程 heap、stack、匿名 mmap 常在这里 |
| `Mapped` | 被 mmap 到进程地址空间的文件页 | 动态库、文件映射、部分共享内存会体现 |
| `Shmem` | tmpfs、共享内存、部分匿名共享映射 | `/dev/shm`、tmpfs 文件、共享内存用多会升高 |
| `ShmemHugePages` | 共享内存使用的透明大页 | THP 场景下出现 |
| `ShmemPmdMapped` | 通过 PMD 级大页映射的共享内存 | 偏底层，常用于判断 THP 映射状态 |

### 4.4 swap 与压缩 swap

| 字段 | 含义 | 怎么理解 |
| --- | --- | --- |
| `SwapTotal` | swap 总大小 | 可能是 swap 分区、swap 文件、zram 等 |
| `SwapFree` | swap 剩余大小 | 低说明 swap 空间快满 |
| `Zswap` | zswap 池当前占用的压缩内存 | zswap 是把换出页先压缩放 RAM |
| `Zswapped` | 被 zswap 接收的原始数据量 | 通常大于 `Zswap`，反映压缩前大小 |

### 4.5 脏页与写回

| 字段 | 含义 | 怎么理解 |
| --- | --- | --- |
| `Dirty` | 已修改但还没写回磁盘的文件页 | 写入很多文件时会升高 |
| `Writeback` | 正在写回磁盘的页 | 长时间很高可能是存储慢或写回堵塞 |
| `WritebackTmp` | FUSE 等临时写回缓冲 | 桌面、用户态文件系统可能看到 |
| `NFS_Unstable` | NFS 已发出但还没确认稳定落盘的数据 | NFS 场景才常见 |
| `Bounce` | bounce buffer，占给不能直接访问高端内存的设备 | 现代系统通常很低 |

### 4.6 内核自身占用

| 字段 | 含义 | 怎么理解 |
| --- | --- | --- |
| `Slab` | 内核 slab/slub 对象缓存总量 | dentry、inode、网络对象等都可能在这里 |
| `SReclaimable` | slab 中可回收部分 | 文件系统缓存常在这里，压力下可回收 |
| `SUnreclaim` | slab 中不可回收部分 | 长期升高更值得关注 |
| `KReclaimable` | 内核可回收分配，包含 `SReclaimable` 和其他可回收内核内存 | 新内核更常见 |
| `KernelStack` | 线程内核栈占用 | 线程数很多时会上升 |
| `PageTables` | 页表占用内存 | 进程多、映射多、虚拟地址空间碎时会上升 |
| `SecPageTables` | 二级页表相关内存，比如虚拟化或安全机制 | 依赖架构和配置 |
| `Percpu` | per-CPU 变量占用 | CPU 数越多可能越大 |
| `VmallocTotal` | vmalloc 虚拟地址空间总量 | 是虚拟空间，不代表真实占用 |
| `VmallocUsed` | vmalloc 当前使用量 | 内核模块、大块非连续内存映射会用 |
| `VmallocChunk` | 最大连续 vmalloc 虚拟空间块，旧字段常见 | 新内核可能不再有意义 |

### 4.7 提交量与 overcommit

| 字段 | 含义 | 怎么理解 |
| --- | --- | --- |
| `CommitLimit` | 按 overcommit 策略估算的可承诺内存上限 | 和 RAM、swap、`vm.overcommit_ratio` 有关 |
| `Committed_AS` | 已经向进程承诺的虚拟内存总量 | 可能远大于真实 RAM，因为只是“承诺” |

核心直觉：程序 `malloc()` 成功，Linux 只是承诺“将来你真用时尽量给你”。只有写入页面导致缺页时，才真正分配物理页。

### 4.8 大页与透明大页

| 字段 | 含义 | 怎么理解 |
| --- | --- | --- |
| `AnonHugePages` | 匿名透明大页占用 | JVM、数据库、大内存进程可能较高 |
| `FileHugePages` | 文件页使用的大页 | 与文件映射和 THP 配置有关 |
| `FilePmdMapped` | 文件页以 PMD 大页方式映射的量 | 偏底层分析字段 |
| `HugePages_Total` | hugetlb 预留大页总数 | 显式大页池，不同于普通 THP |
| `HugePages_Free` | hugetlb 空闲大页数 | 显式大页池剩余 |
| `HugePages_Rsvd` | 已被承诺但尚未实际分配的大页 | 应用已预定 |
| `HugePages_Surp` | 超出常规池的临时大页 | 受 hugetlb 配置影响 |
| `Hugepagesize` | hugetlb 单个大页大小 | 常见 2 MiB，也可能 1 GiB |
| `Hugetlb` | hugetlb 消耗的总内存 | 显式大页池占用 |

### 4.9 直接映射与架构相关字段

| 字段 | 含义 | 怎么理解 |
| --- | --- | --- |
| `DirectMap4k` | 内核直接映射区中用 4 KiB 页映射的内存 | x86 常见 |
| `DirectMap2M` | 直接映射区中用 2 MiB 页映射的内存 | 大页映射可减少 TLB 压力 |
| `DirectMap1G` | 直接映射区中用 1 GiB 页映射的内存 | 依赖 CPU 和内核配置 |
| `HardwareCorrupted` | 硬件错误标记不可用的内存 | ECC/内存故障相关 |

## 5. 进程内存字段

### 5.1 `/proc/<pid>/status`

| 字段 | 含义 | 怎么理解 |
| --- | --- | --- |
| `VmPeak` | 进程历史最大虚拟内存 | 峰值，不代表当前占用 |
| `VmSize` | 当前虚拟地址空间大小 | 类似 top 的 `VIRT` |
| `VmLck` | 被锁住不能换出的内存 | 来自 `mlock()` |
| `VmPin` | 被 pin 住的内存 | 常和 DMA、驱动、RDMA 等有关 |
| `VmHWM` | 历史最大 RSS | high water mark |
| `VmRSS` | 当前 RSS | 当前驻留 RAM 的总量 |
| `RssAnon` | RSS 中匿名页部分 | heap、stack、匿名 mmap |
| `RssFile` | RSS 中文件映射部分 | 动态库、mmap 文件、page cache 映射 |
| `RssShmem` | RSS 中共享内存部分 | tmpfs、SysV shm、共享匿名映射 |
| `VmData` | 数据段、heap 等可写私有区域 | 粗略看堆相关内存 |
| `VmStk` | 用户态栈大小 | 线程多时注意每线程栈 |
| `VmExe` | 可执行代码段大小 | 通常较小 |
| `VmLib` | 共享库映射大小 | 动态库多会增大 |
| `VmPTE` | 页表占用 | 映射多时会升高 |
| `VmSwap` | 该进程被换出的匿名私有页 | 不包含所有共享 swap 场景 |
| `HugetlbPages` | 进程使用的 hugetlb 大页 | 数据库等可能用 |

### 5.2 `/proc/<pid>/maps`

每一行是一段 VMA，格式大概是：

```text
address           perms offset  dev   inode pathname
00400000-00452000 r-xp 00000000 08:01 12345 /usr/bin/cat
```

| 字段 | 含义 |
| --- | --- |
| `address` | 虚拟地址范围，左闭右开 |
| `perms` | 权限：`r` 可读、`w` 可写、`x` 可执行、`s` 共享、`p` 私有 COW |
| `offset` | 文件映射中的偏移 |
| `dev` | 设备号 |
| `inode` | 文件 inode |
| `pathname` | 映射来源，如文件、`[heap]`、`[stack]`、`[vdso]` |

常见特殊区域：

| 区域 | 含义 |
| --- | --- |
| `[heap]` | 传统 `brk()` 堆 |
| `[stack]` | 主线程栈 |
| `[vdso]` | 内核映射给用户态的快速系统调用辅助页 |
| `[vvar]` | vDSO 需要的只读变量页 |
| `[anon:name]` | 命名匿名映射，新内核和运行时可能使用 |

### 5.3 `/proc/<pid>/smaps`

`smaps` 是按 VMA 展开的详细账本。最常用字段：

| 字段 | 含义 | 怎么理解 |
| --- | --- | --- |
| `Size` | 这段 VMA 的虚拟大小 | 只是地址空间大小 |
| `Rss` | 这段当前驻留 RAM 的大小 | 真实在内存里的部分 |
| `Pss` | 按比例分摊共享页后的大小 | 分析“这个进程公平占用”优先看它 |
| `Shared_Clean` | 共享且干净的页 | 多为共享库、只读文件映射 |
| `Shared_Dirty` | 共享且脏的页 | 共享可写映射被修改 |
| `Private_Clean` | 私有且干净的页 | 可丢弃或重读 |
| `Private_Dirty` | 私有且脏的页 | 进程独占、通常是真实压力来源 |
| `Referenced` | 最近被访问过的页 | 内核 reclaim 参考 |
| `Anonymous` | 匿名页 | heap、stack、匿名 mmap |
| `LazyFree` | `MADV_FREE` 标记、可在压力下丢弃的页 | 程序说“这些页不用急着保留” |
| `AnonHugePages` | 匿名透明大页 | 判断 THP |
| `ShmemPmdMapped` | shmem 大页映射 | 偏底层 |
| `FilePmdMapped` | 文件大页映射 | 偏底层 |
| `Shared_Hugetlb` | 共享 hugetlb 大页 | 显式大页 |
| `Private_Hugetlb` | 私有 hugetlb 大页 | 显式大页 |
| `Swap` | 被换出的大小 | 说明这段有页不在 RAM |
| `SwapPss` | 按比例分摊后的 swap | 多进程共享 swap 时更公平 |
| `Locked` | 被锁住的页 | 不能 swap |
| `THPeligible` | 是否适合透明大页 | 1 表示可能符合条件 |
| `VmFlags` | 这段 VMA 的内核标志 | 需要查 `man proc_pid_smaps` 逐个解释 |

`smaps_rollup` 是整个进程的汇总版，通常更适合快速看 PSS。

## 6. `top` / `ps` 里常见字段

| 字段 | 含义 | 注意点 |
| --- | --- | --- |
| `VIRT` | 虚拟地址空间大小 | 包含未实际使用、共享库、mmap、预留空间 |
| `RES` | resident memory，类似 RSS | 包含共享页，会重复计算 |
| `SHR` | 估算共享内存 | 不等于所有共享页的精确值 |
| `%MEM` | RSS / 物理内存总量 | 共享页会让多个进程看起来都占很多 |
| `DATA` | 数据段加 heap 等 | 工具实现可能不同 |
| `SWAP` | 被换出的估算量 | 以 `/proc` 和工具算法为准 |

新手经验：判断单个进程“真实压力”优先看 `smaps_rollup` 的 `Pss`、`Private_Dirty`、`Swap`，不要只看 `VIRT`。

## 7. `/proc/vmstat` 事件字段

`/proc/vmstat` 是计数器，适合观察“变化速度”。单次看绝对值意义不大，建议间隔几秒做差值。

| 字段 | 含义 | 异常信号 |
| --- | --- | --- |
| `pgfault` | 总缺页次数，包含 minor fault | 上升很快不一定坏，程序正常按需分配也会触发 |
| `pgmajfault` | major fault，需要磁盘 I/O 的缺页 | 持续升高通常说明性能压力 |
| `pgpgin` | 从块设备读入的页数量 | I/O 读压力参考 |
| `pgpgout` | 写出到块设备的页数量 | I/O 写压力参考 |
| `pswpin` | swap in 次数 | 持续升高说明在换入 |
| `pswpout` | swap out 次数 | 持续升高说明在换出 |
| `pgscan_kswapd` | kswapd 后台扫描页 | 内存压力增大时升高 |
| `pgscan_direct` | 进程自己被迫直接扫描回收 | 升高通常比 kswapd 更危险，可能卡顿 |
| `pgsteal_kswapd` | kswapd 成功回收页 | 配合 scan 看回收效率 |
| `pgsteal_direct` | direct reclaim 成功回收页 | direct reclaim 多说明分配路径受阻 |
| `compact_stall` | 内存规整导致阻塞 | 申请大块连续页时可能出现 |
| `compact_success` | 内存规整成功次数 | 大页或高阶分配相关 |
| `oom_kill` | OOM kill 次数 | 非 0 且增加说明发生过杀进程 |
| `pgactivate` | 页被提升为 active | 工作集活跃 |
| `pgdeactivate` | 页被降为 inactive | 回收候选增多 |

## 8. cgroup v2 内存字段

容器、systemd 服务、Kubernetes 都常用 cgroup 限制内存。路径通常在 `/sys/fs/cgroup/...`。

| 文件/字段 | 含义 | 怎么理解 |
| --- | --- | --- |
| `memory.current` | 当前 cgroup 内存占用 | 容器内存实时值 |
| `memory.peak` | 历史峰值 | 排查尖峰有用 |
| `memory.min` | 强保护下限 | 尽量不回收 |
| `memory.low` | 软保护下限 | 有压力时尽量少回收 |
| `memory.high` | 节流阈值 | 超过后进程可能被 reclaim 拖慢 |
| `memory.max` | 硬上限 | 超过可能触发 cgroup OOM |
| `memory.swap.current` | 当前 swap 使用 | cgroup 维度 swap |
| `memory.swap.max` | swap 硬上限 | 限制 swap |
| `memory.events` | low/high/max/oom/oom_kill 事件计数 | 观察是否被限流或 OOM |
| `memory.stat anon` | 匿名内存 | heap、stack 等 |
| `memory.stat file` | 文件缓存 | page cache |
| `memory.stat kernel` | 内核内存 | 新内核字段 |
| `memory.stat slab` | slab 内存 | 内核对象缓存 |
| `memory.stat sock` | socket buffer | 网络服务常看 |
| `memory.stat shmem` | 共享内存/tmpfs | `/dev/shm` 等 |
| `memory.stat file_dirty` | 脏文件页 | 写回压力 |
| `memory.stat file_writeback` | 正在写回页 | 存储压力 |
| `memory.stat pgfault` | 缺页次数 | cgroup 内 |
| `memory.stat pgmajfault` | major fault 次数 | cgroup 内 I/O 缺页 |
| `memory.stat workingset_refault_*` | 工作集 refault | 缓存被回收后又访问，说明内存可能偏紧 |

## 9. 页表和 PTE 标志速查

这些字段通常不会直接在普通命令里完整显示，但理解它们能帮你看懂缺页、权限、COW。

| 标志 | 含义 | 典型作用 |
| --- | --- | --- |
| `present` | 页当前是否在物理内存 | 不在时访问会触发缺页 |
| `writable` | 是否可写 | 写只读页会触发保护异常或 COW |
| `user` | 用户态是否可访问 | 防止用户态访问内核页 |
| `accessed` / young | 最近是否访问过 | 页面回收算法参考 |
| `dirty` | 是否被写脏 | 写回和回收参考 |
| `execute disable` / NX | 是否禁止执行 | 安全保护，防止数据页执行 |
| `global` | TLB 刷新时是否保留 | 内核映射常用 |
| `huge` | 是否大页映射 | 减少 TLB 压力 |
| `soft-dirty` | 软件跟踪页是否被写过 | checkpoint、增量同步可用 |
| `exclusive` | pagemap 中表示页是否独占映射 | 分析共享/独占有用 |
| `swapped` | pagemap 中表示页是否在 swap | 访问时需要换入 |

## 10. 常用内存相关系统调用

| 接口 | 做什么 | 常见用途 |
| --- | --- | --- |
| `brk()` / `sbrk()` | 调整传统 heap 边界 | `malloc` 可能使用，但现代分配器也大量用 `mmap` |
| `mmap()` | 建立内存映射 | 文件映射、匿名映射、大块分配、共享内存 |
| `munmap()` | 解除映射 | 释放 mmap 区域 |
| `mprotect()` | 修改 VMA 权限 | JIT、保护页、只读/可写切换 |
| `madvise()` | 给内核内存使用建议 | `MADV_DONTNEED`、`MADV_FREE`、`MADV_HUGEPAGE` |
| `msync()` | 同步 mmap 文件修改到磁盘 | 文件映射写入后刷盘 |
| `mlock()` / `munlock()` | 锁定/解锁内存，防止 swap | 实时程序、密钥材料 |
| `mlockall()` | 锁住进程全部地址空间 | 实时场景 |
| `mincore()` | 查询页是否驻留 RAM | 缓存诊断 |
| `shmget()` / `shmat()` | SysV 共享内存 | 老式共享内存接口 |
| `memfd_create()` | 创建匿名内存文件 | 现代共享内存、沙箱、IPC |
| `userfaultfd()` | 用户态处理缺页 | 迁移、快照、虚拟化 |

## 11. 常见内核调参

这些参数通常在 `/proc/sys/vm/` 下，也可用 `sysctl` 查看。

| 参数 | 含义 | 新手备注 |
| --- | --- | --- |
| `vm.swappiness` | 倾向使用 swap 的程度 | 0 到 200，新内核语义更偏“相对回收成本” |
| `vm.overcommit_memory` | 虚拟内存承诺策略 | 0 启发式，1 总是允许，2 严格限制 |
| `vm.overcommit_ratio` | 严格 overcommit 时 RAM 可承诺比例 | 影响 `CommitLimit` |
| `vm.dirty_ratio` | 脏页占内存比例上限 | 到阈值进程可能被迫写回 |
| `vm.dirty_background_ratio` | 后台写回启动阈值 | 到阈值唤醒后台写回 |
| `vm.dirty_bytes` | 用字节设置脏页上限 | 和 ratio 二选一 |
| `vm.dirty_background_bytes` | 用字节设置后台写回阈值 | 和 background ratio 二选一 |
| `vm.min_free_kbytes` | 内核保留的最低空闲内存 | 太低可能分配失败，太高浪费 |
| `vm.max_map_count` | 单进程最大 VMA 数量 | Elasticsearch、数据库常调 |
| `vm.drop_caches` | 手动丢 page cache/slab 缓存 | 调试用，不建议日常定时执行 |
| `vm.nr_hugepages` | hugetlb 大页池数量 | 显式大页配置 |
| `vm.compaction_proactiveness` | 主动内存规整积极程度 | 大页/高阶分配相关 |
| `vm.watermark_scale_factor` | 内存水位缩放 | 影响回收触发时机 |

## 12. 常见现象怎么判断

| 现象 | 先看什么 | 可能原因 |
| --- | --- | --- |
| `free` 显示 free 很低 | `MemAvailable`、`Cached` | 可能只是 page cache 多 |
| 机器开始卡顿 | `vmstat 1`、`pgmajfault`、`pswpin/out` | swap 抖动、direct reclaim、I/O 慢 |
| 某进程看起来占很多 | `smaps_rollup` 的 `Pss`、`Private_Dirty` | RSS 可能重复计算共享页 |
| `Committed_AS` 远大于内存 | `overcommit_memory`、`CommitLimit` | 虚拟内存承诺，不一定已实际分配 |
| slab 很高 | `slabtop`、`SReclaimable`、`SUnreclaim` | 文件系统缓存、内核对象、可能泄漏 |
| page cache 很高 | `Cached`、`Active(file)`、`Inactive(file)` | 文件读写多，通常可回收 |
| swap 已使用 | `pswpin/out` 是否持续增加 | 只用了一点不一定有问题，频繁换入换出才危险 |
| 容器 OOM | `memory.events`、`memory.max`、dmesg | cgroup 上限触发，不一定是整机没内存 |
| major fault 高 | `pgmajfault`、进程 `majflt` | 文件映射缺页、swap in、磁盘 I/O |
| THP 导致延迟 | `AnonHugePages`、`compact_stall` | 大页分配/规整可能带来抖动 |

## 13. 学习路线

建议按这个顺序学，不容易迷路：

1. 地址空间：虚拟地址、物理地址、页表、MMU、TLB。
2. 进程内存：代码段、数据段、heap、stack、mmap、VMA。
3. 缺页：minor fault、major fault、按需分配、COW。
4. 整机内存：`MemFree`、`MemAvailable`、page cache、slab。
5. 回收机制：LRU、kswapd、direct reclaim、swap、OOM。
6. 高级主题：NUMA、THP、hugetlb、cgroup、内存压缩。
7. 内核源码：`mm_struct`、`vm_area_struct`、`struct page`、buddy、slab。

## 14. 内核源码里常见结构体

你之后读源码会反复遇到这些名字：

| 结构体/概念 | 含义 | 大概位置 |
| --- | --- | --- |
| `struct page` | 内核描述一个物理页的核心结构 | `include/linux/mm_types.h` |
| `struct folio` | 表示一组连续页的新抽象 | `include/linux/mm_types.h` |
| `struct mm_struct` | 一个进程的用户态内存描述符 | `include/linux/mm_types.h` |
| `struct vm_area_struct` | 一个 VMA 的描述符 | `include/linux/mm_types.h` |
| `pgd/p4d/pud/pmd/pte` | 多级页表层级 | 架构相关头文件 |
| `zone` | 内存区域，如 DMA、Normal、Movable | `include/linux/mmzone.h` |
| `node` | NUMA 节点 | `include/linux/mmzone.h` |
| buddy allocator | 按 2 的阶管理连续物理页 | `mm/page_alloc.c` |
| slab/slub | 管理小对象缓存 | `mm/slub.c` |
| reclaim | 内存回收路径 | `mm/vmscan.c` |
| compaction | 内存规整，制造连续页 | `mm/compaction.c` |
| OOM killer | 内存不足杀进程 | `mm/oom_kill.c` |

## 15. 一页版速记

| 你看到的词 | 先翻译成 |
| --- | --- |
| `MemFree` | 完全没用的内存 |
| `MemAvailable` | 还能比较安全给新程序用的内存 |
| `Cached` | 文件内容缓存，可回收 |
| `Buffers` | 块设备缓冲 |
| `AnonPages` | 进程匿名内存，heap/stack 等 |
| `Slab` | 内核对象缓存 |
| `SReclaimable` | 可回收 slab |
| `SUnreclaim` | 不可回收 slab |
| `Dirty` | 改了还没写盘 |
| `Writeback` | 正在写盘 |
| `Committed_AS` | 已承诺给进程的虚拟内存 |
| `RSS` | 当前在 RAM 的进程页面 |
| `PSS` | 共享页按比例分摊后的占用 |
| `VIRT` | 进程虚拟地址空间 |
| `RES` | top 里的 RSS |
| `SHR` | top 估算共享页 |
| `pgmajfault` | 需要 I/O 的缺页 |
| `pswpin/pswpout` | swap 换入/换出 |
| `memory.current` | cgroup 当前内存 |
| `memory.max` | cgroup 硬上限 |

## 16. 参考资料

- Linux kernel docs: `/proc` filesystem: <https://docs.kernel.org/filesystems/proc.html>
- Linux kernel docs: memory management: <https://docs.kernel.org/mm/index.html>
- Linux kernel docs: pagemap: <https://docs.kernel.org/admin-guide/mm/pagemap.html>
- Linux kernel docs: overcommit accounting: <https://docs.kernel.org/mm/overcommit-accounting.html>
- Linux kernel docs: cgroup v2: <https://docs.kernel.org/admin-guide/cgroup-v2.html>
- Linux man-pages: `proc_meminfo(5)`: <https://man7.org/linux/man-pages/man5/proc_meminfo.5.html>
- Linux man-pages: `proc_pid_smaps(5)`: <https://man7.org/linux/man-pages/man5/proc_pid_smaps.5.html>
- Linux man-pages: `mmap(2)`: <https://man7.org/linux/man-pages/man2/mmap.2.html>
- Linux man-pages: `madvise(2)`: <https://man7.org/linux/man-pages/man2/madvise.2.html>
- Linux man-pages: `mprotect(2)`: <https://man7.org/linux/man-pages/man2/mprotect.2.html>
