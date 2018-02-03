`wait`、`notify` 和 `notifyAll` 方法只能被该对象 monitor 的持有者调用，成为 `owner of a object's monitor` 只能通过如下 3 种方式：

* 执行该对象的 `synchronized instance method`
* 执行使用该对象同步（`synchronized (object)`）的 `synchronized statement`
* 对于 `Class` 类型，执行该类的 `synchronized static method`

注意：Only **one thread** at a time can own an object's monitor.