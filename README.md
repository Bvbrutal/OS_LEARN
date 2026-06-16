# OS_LEARN

这是一个从零学习操作系统的笔记工程。当前主题从 Linux 内存管理开始，重点先解决两个问题：

- 看懂 Linux 暴露出来的内存字段，比如 `/proc/meminfo`、`/proc/<pid>/status`、`/proc/<pid>/smaps`。
- 建立内存管理的基础地图，比如虚拟内存、页表、缺页、RSS、page cache、swap、OOM、cgroup。

## 学习入口

- [Linux 内存管理字段与接口速查表](docs/linux-memory-management-cheatsheet.md)
- [Linux 内存管理上手实验](docs/linux-memory-hands-on-labs.md)
- [Linux 内存管理新手词典](docs/linux-memory-glossary.md)

## 推荐学习顺序

1. 先读“新手地图”，知道 Linux 内存管理大概在解决什么问题。
2. 再读 `/proc/meminfo` 字段表，学会看整机内存。
3. 接着读进程内存字段，学会看某个进程到底占了多少。
4. 打开实验手册，在 Linux 或 WSL 里亲手观察字段变化。
5. 遇到陌生缩写时，用新手词典回查。
6. 最后读接口和调参，把命令、系统调用、内核机制串起来。

## 当前内容地图

| 文档 | 适合什么时候看 | 你能获得什么 |
| --- | --- | --- |
| [字段与接口速查表](docs/linux-memory-management-cheatsheet.md) | 想系统梳理字段含义时 | `/proc/meminfo`、进程字段、cgroup、系统调用、调参 |
| [上手实验](docs/linux-memory-hands-on-labs.md) | 想动手练命令时 | `free`、`meminfo`、`smaps`、缺页、swap、cgroup 的观察方法 |
| [新手词典](docs/linux-memory-glossary.md) | 读资料遇到术语时 | VMA、RSS、PSS、COW、THP、OOM、NUMA 等术语解释 |

## 小白学习建议

不要一开始就啃内核源码。更稳的路线是：

1. 先学会读命令输出。
2. 再理解字段背后的概念。
3. 然后通过实验看到字段变化。
4. 最后再去看 `mm/` 目录里的内核源码。
