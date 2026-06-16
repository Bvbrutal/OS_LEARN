# Linux 内存管理新手词典

这份词典用于快速翻译内存管理术语。建议你读速查表或内核资料时，遇到陌生词就回到这里查。

## 1. 地址与页

| 术语 | 中文理解 | 典型出现位置 |
| --- | --- | --- |
| virtual address | 虚拟地址，进程看到的地址 | 程序指针、`/proc/<pid>/maps` |
| physical address | 物理地址，真实 RAM 地址 | 内核、驱动、页表 |
| address space | 地址空间，一个进程可见的虚拟地址范围 | `mm_struct`、`VmSize` |
| page | 页，内存管理基本单位 | `PAGE_SIZE`、缺页 |
| page frame | 页框，物理内存里的页槽位 | PFN、pagemap |
| PFN | page frame number，页框编号 | `/proc/<pid>/pagemap` |
| page size | 页大小，常见 4 KiB | `getconf PAGE_SIZE` |
| huge page | 大页，比如 2 MiB 或 1 GiB | THP、hugetlb |
| compound page | 复合页，由多个普通页组成 | 大页、folio |
| folio | 新内核中表示一组页的抽象 | 内核源码 |

## 2. MMU、TLB、页表

| 术语 | 中文理解 | 典型出现位置 |
| --- | --- | --- |
| MMU | 内存管理单元，硬件地址转换器 | CPU 架构资料 |
| TLB | 地址转换缓存 | 性能分析 |
| page table | 页表，虚拟地址到物理页的映射表 | 页表源码、`PageTables` |
| PTE | 页表项，记录一个页的映射和权限 | 页表、缺页、COW |
| PGD/P4D/PUD/PMD/PTE | 多级页表层级 | Linux 页表源码 |
| present bit | 页是否在物理内存中 | 缺页判断 |
| dirty bit | 页是否被写脏 | 写回、回收 |
| accessed bit | 页是否最近被访问 | LRU、回收 |
| NX bit | 不可执行位 | 安全保护 |
| page walk | 硬件或内核遍历页表找映射 | TLB miss |
| TLB shootdown | 多核间同步清除 TLB | 页表修改性能 |

## 3. 进程内存

| 术语 | 中文理解 | 典型出现位置 |
| --- | --- | --- |
| VMA | 一段连续虚拟内存区域 | `/proc/<pid>/maps` |
| heap | 堆，动态分配内存区域 | `[heap]`、`malloc` |
| stack | 栈，函数调用和局部变量 | `[stack]`、线程 |
| mmap | 内存映射，也指 `mmap()` 接口 | 文件映射、匿名映射 |
| anonymous memory | 匿名内存，不直接对应普通文件 | heap、stack、匿名 mmap |
| file-backed memory | 文件映射内存 | 动态库、mmap 文件 |
| shared memory | 共享内存，多个进程可见 | shmem、tmpfs、SysV shm |
| private mapping | 私有映射，写时复制 | `maps` 权限里的 `p` |
| shared mapping | 共享映射，修改可被共享 | `maps` 权限里的 `s` |
| COW | copy-on-write，写时复制 | `fork()`、私有文件映射 |
| RSS | 当前驻留在 RAM 的页面量 | `VmRSS`、`RES` |
| PSS | 共享页按比例分摊后的占用 | `smaps`、`smaps_rollup` |
| USS | 进程独占内存 | 工具计算，非固定 `/proc` 字段 |
| VIRT | 虚拟地址空间大小 | `top` |
| RES | 驻留内存，类似 RSS | `top` |
| SHR | 共享内存估算 | `top` |

## 4. 分配器

| 术语 | 中文理解 | 典型出现位置 |
| --- | --- | --- |
| buddy allocator | 伙伴系统，分配连续物理页 | `mm/page_alloc.c` |
| order | 连续页阶数，`2^order` 个页 | 高阶分配 |
| high-order allocation | 高阶分配，申请多个连续页 | 大页、网络、驱动 |
| slab | 小对象缓存思想 | `Slab`、`slabtop` |
| slub | Linux 常用 slab 实现 | `mm/slub.c` |
| kmalloc | 内核小块连续内存分配 | 驱动、内核模块 |
| vmalloc | 内核虚拟连续、物理不一定连续的分配 | `VmallocUsed` |
| malloc | 用户态堆分配接口 | libc、应用程序 |
| arena | malloc 分配器内部区域 | glibc 多线程内存 |
| fragmentation | 碎片化 | 大页失败、高阶分配失败 |

## 5. 文件缓存与写回

| 术语 | 中文理解 | 典型出现位置 |
| --- | --- | --- |
| page cache | 文件内容缓存 | `Cached` |
| buffer cache | 块设备缓冲 | `Buffers` |
| dirty page | 被修改但未写盘的页 | `Dirty` |
| writeback | 正在写回磁盘 | `Writeback` |
| flush | 刷盘，把脏数据提交到存储 | `sync`、`fsync` |
| fsync | 同步文件数据到磁盘 | 数据库、日志 |
| readahead | 预读，提前读后续文件页 | 顺序读性能 |
| tmpfs | 基于内存的文件系统 | `/dev/shm`、`Shmem` |
| dentry | 目录项缓存对象 | `slabtop` |
| inode cache | inode 缓存 | `slabtop` |

## 6. 缺页与异常

| 术语 | 中文理解 | 典型出现位置 |
| --- | --- | --- |
| page fault | 缺页或页访问异常 | `/usr/bin/time -v` |
| minor fault | 不需要磁盘 I/O 的缺页 | 按需分配、COW |
| major fault | 需要磁盘 I/O 的缺页 | 文件读取、swap in |
| demand paging | 按需分页，用到时才分配或读入 | mmap、匿名页 |
| protection fault | 权限错误导致的异常 | 写只读页、执行 NX 页 |
| segmentation fault | 访问非法地址或权限错误 | 程序崩溃 |
| refault | 页面被回收后又被访问 | workingset 判断 |

## 7. 回收、swap、OOM

| 术语 | 中文理解 | 典型出现位置 |
| --- | --- | --- |
| reclaim | 内存回收 | `vmscan`、`pgscan` |
| LRU | 最近最少使用的近似链表 | active/inactive |
| active list | 活跃页链表 | `Active` |
| inactive list | 非活跃页链表，优先回收 | `Inactive` |
| kswapd | 后台内存回收线程 | `pgscan_kswapd` |
| direct reclaim | 进程分配时被迫同步回收 | `pgscan_direct` |
| swap | 把匿名页换出到磁盘或压缩设备 | `SwapTotal`、`VmSwap` |
| swap in | 从 swap 换回内存 | `pswpin`、`vmstat si` |
| swap out | 从内存换出到 swap | `pswpout`、`vmstat so` |
| thrashing | 频繁换入换出导致系统变慢 | `si/so` 持续高 |
| OOM | out of memory，内存不足 | `dmesg`、`oom_kill` |
| OOM killer | 内核选择并杀掉进程释放内存 | `oom_score` |
| oom_score | 进程被 OOM killer 选中的分数 | `/proc/<pid>/oom_score` |
| oom_score_adj | 调整 OOM 倾向 | `/proc/<pid>/oom_score_adj` |

## 8. NUMA 与大页

| 术语 | 中文理解 | 典型出现位置 |
| --- | --- | --- |
| NUMA | 非统一内存访问，多 CPU 节点内存距离不同 | 服务器 |
| NUMA node | NUMA 节点 | `numactl -H` |
| local memory | 本地节点内存 | NUMA 性能 |
| remote memory | 远端节点内存 | 延迟更高 |
| memory policy | NUMA 内存策略 | `numactl` |
| THP | transparent huge page，透明大页 | `AnonHugePages` |
| hugetlb | 显式大页机制 | `HugePages_Total` |
| compaction | 内存规整，整理出连续页 | `compact_stall` |
| PMD mapped | PMD 级别大页映射 | `FilePmdMapped` |

## 9. cgroup 与容器

| 术语 | 中文理解 | 典型出现位置 |
| --- | --- | --- |
| cgroup | 控制组，限制和统计资源 | 容器、systemd |
| cgroup v2 | 新版统一 cgroup 层级 | `/sys/fs/cgroup` |
| memory.current | 当前 cgroup 内存占用 | 容器排查 |
| memory.max | cgroup 内存硬上限 | OOM 限制 |
| memory.high | cgroup 软节流阈值 | 性能抖动 |
| memory.low | 内存保护阈值 | 服务保护 |
| memory.events | 内存事件计数 | high、oom、oom_kill |
| container OOM | 容器内部达到 cgroup 限制 | Kubernetes、Docker |
| pod memory limit | Kubernetes Pod 内存上限 | cgroup `memory.max` |

## 10. 内核源码关键词

| 术语 | 中文理解 | 常见源码位置 |
| --- | --- | --- |
| `struct page` | 描述物理页 | `include/linux/mm_types.h` |
| `struct folio` | 描述一个或多个页 | `include/linux/mm_types.h` |
| `struct mm_struct` | 描述进程地址空间 | `include/linux/mm_types.h` |
| `struct vm_area_struct` | 描述 VMA | `include/linux/mm_types.h` |
| `struct zone` | 描述内存区域 | `include/linux/mmzone.h` |
| `pg_data_t` | 描述 NUMA 节点内存 | `include/linux/mmzone.h` |
| `handle_mm_fault` | 处理缺页的关键函数 | `mm/memory.c` |
| `do_mmap` | 创建 mmap 映射 | `mm/mmap.c` |
| `do_page_fault` | 架构相关缺页入口 | `arch/*/mm/fault.c` |
| `try_to_free_pages` | 尝试回收页面 | `mm/vmscan.c` |
| `out_of_memory` | OOM 处理入口之一 | `mm/oom_kill.c` |

## 11. 新手最容易误解的 10 件事

| 误解 | 正确理解 |
| --- | --- |
| `free` 低就是没内存 | Linux 会用空闲内存做缓存，先看 `MemAvailable` |
| `Cached` 高是内存泄漏 | 多数情况下是 page cache，可回收 |
| `VIRT` 大就是占内存大 | `VIRT` 是虚拟空间，可能只是预留 |
| `RSS` 就是进程真实独占 | RSS 会重复计算共享页 |
| `PSS` 没用 | 多进程共享库和容器场景，PSS 很有价值 |
| swap 有使用就是坏事 | 关键看是否频繁 `swap in/out` |
| 缺页就是错误 | minor fault 是正常按需分配机制 |
| OOM 一定是整机没内存 | 容器可能是 cgroup 上限触发 |
| drop caches 可以优化系统 | 它常让系统更慢，主要用于测试 |
| 大页一定更快 | THP/hugetlb 可能提升性能，也可能带来延迟和碎片问题 |

