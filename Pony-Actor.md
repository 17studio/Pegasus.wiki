### 什么时候用Actor？
  actor是把程序并行化的工作，如果程序不需要考虑并行化，不使用actor。当需要并行化时，先从系统架构角度思考如何并行化。
  如：定义主actor，管理协调各个负责执行任务的actor。

  actor.be被调用时，会进入scheduler并行执行，所以，独立个体需要执行：耗时操作/并行操作，考虑使用actor定义。

### Actor与状态机
  Actor自身的be调用，以次序方式执行，当需要控制某个be满足特定状态才可以执行时，可以采用状态机机制

### Actor调用actor？Actor in Actor？
  假如有一个actor，被另外一个actor调用其be，则be被调用时，采用并行的方式执行be排序，无法控制be的排序
  https://patterns.ponylang.org/async/access.html

  如果需要把某个actor的多个be操作进行顺序操作，形成原子操作，可以把多个be操作设置为在同一个actor中的be回调，
  通过传入fun参数的方式，由actor.be调用，pony语言提供了单actor同一be顺序执行的特性
  https://tutorial.ponylang.org/types/actors.html

### 耗时操作的次序控制
  延时操作有两种处理方式，一种是顺序操作，把延时操作设置为be，放在一个actor里面顺序执行，利用actor be的次序特性，
  实现延时操作的顺序执行。（如果涉及多个be的次序控制，需要借助actor的自身状态控制或参考Actor in Actor），

  另外一种是并行操作，生成多个actor，把任务分发到多个actor中，通过actor自身的属性来判断并行的任务是否完成，
  再把任务的结果进行收集。