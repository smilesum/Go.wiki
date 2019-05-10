## GPM模型
    1.M: 内核线程， 
    2.P: 处理器，维护一个协程run queue
    3.G: 一个协程

## 调度模式
    1. 当一个G进行系统调用时，处理器会放弃这个G,然后去调度到其他的M上。
    2. P除了用自己的run queue以外，还会定期检查全局的run queue,避免其中的G饥饿

> 参考：https://juejin.im/entry/5b3f2f166fb9a04fb900b119 