### 什么时候用Actor？如何使用Actor？
  actor用于程序并行化，受PonyLang设计思想影响，actor被大范围使用。当需要并行化时，先从系统架构角度思考如何并行化。
  如：定义主actor，管理协调各个负责执行任务的actor。建议，参考Erlang的程序架构。

  PonyLang为了实现语义层面的NON-BLOCKING（不同于其他语言），把耗时操作都封装成了一个个独立的actor。耗时操作在actor.be被调用时，会进入scheduler执行（使用io loop，如epoll），scheduler会托管IO操作，并在完成时通知相应的actor（底层实现是回调，从语言层面是看到acotr被唤醒）。在此时，必须采用多actor的方式思考如何构造程序。

  因为一开始必须思考如何把执行分解到actor中，这形成了与自下往上不一样的设计思想。自下往上的设计方法为，先探索某个功能是否可以实现，形成最小单元，然后通过最小单元的组合，构建大系统。但是因为nonblocking actor对设计的约束，实现某个最小功能单元必须是nonblocking + safety support，这会导致自下往上拆分的单元粒度并不一定符合actor系统的要求，此时需要采用自上往下的设计方法，先设计主流程，然后再依据主流程拆分出颗粒度更小的组件，逐层下分。

### Actor调用actor？Actor in Actor？
  假如有一个actor，被另外多个actor调用其be，则be被调用时，被调用者采用并行的方式执行be排序，无法控制be的排序
  https://patterns.ponylang.org/async/access.html

  如果需要把某个actor的多个be操作进行顺序操作，形成原子操作，可以把多个be操作设置为在同一个actor中的be回调，
  通过传入fun参数的方式，由actor.be调用，pony语言提供了单actor同一be顺序执行的特性
  https://tutorial.ponylang.org/types/actors.html

### Actor与状态机
  Actor自身的be调用，以次序方式执行，当需要控制某个be满足特定状态才可以执行时，可以采用状态机机制

### 耗时操作的次序控制：实现单actor的次序调度
  考虑把延时操作放在单个actor进行处理，可以把延时操作设置为be，由第三方actor顺序调用，利用actor be的次序特性，
  实现延时操作的顺序执行。

  实际使用中，需要考虑到的情况是，主actor需要等待(timer)任务actor完成后，才可以触发下一阶段的任务。此时，需要有一个主控actor负责发出任务，并等待接受来自执行actor的通知（通过actor.be），https://patterns.ponylang.org/async/waiting.html

### 耗时操作的次序控制：实现actor之间的次序调度
  受限于PonyLang的设计，耗时操作被托管到底层的scheduler调用，所以，独立个体需要执行耗时操作时，需要并行操作的实现思路。当多个耗时操作发生时，必须以多actor方式执行，因此涉及多个actor.be的次序控制，此时需要借助actor的自身状态控制。

  多个actor的问题在于，如何完成actor之间的通信（通过调用actor.be，把消息传递过去），在语义上，表达actor之间的通信，需要借助bureaucracy，或者通过一开始把被调用者传过去，并实现被调用者的通知接口。目前语言本身提供的表达，不方便直观体现这点。

  一种经典的情况是并行操作，生成多个actor，把任务分发到多个actor中，通过actor自身的属性来判断并行的任务是否完成，再把任务的结果进行收集（反馈到主actor）。主actor需要等待其他actor的执行，根据其他actor的反馈，再控制下一步的执行逻辑。