ConcurrentHashMap 的设计目标：

* 首要目标：最小化 `update contention` 的前提下，提供近乎无限的并发读取能力（一般指 `get`，也包括 `iterator` 相关操作）；
* 次要目标
  + 空间消耗保持与 `java.util.HashMap` 近乎相同
  + 空表支持高效的多线程初始插入操作

