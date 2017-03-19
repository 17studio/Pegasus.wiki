Welcome to the Pegasus wiki!

### 项目起源

本项目受 [vnpy](https://github.com/vnpy/vnpy) 和 [ponylang](https://github.com/ponylang/ponyc) 启发。目标是开发一个低延时、安全、扩展性好、易用性强的交易平台。我希望通过该项目，锻炼和体现对量化技术平台的理解。

### 技术要点

* 基于软件实现，提供软实时性低延时响应
* 基于高性能INPROC/TCP的松耦合架构
  - https://github.com/zhiyuan2007/IPC-performance-compare
  - http://stackoverflow.com/questions/2635272/fastest-low-latency-method-for-inter-process-communication-between-java-and-c
  - https://github.com/rigtorp/ipc-bench
  - https://www.zhihu.com/question/25303706
  - http://nanomsg.org/documentation-zeromq.html
* 业务逻辑采用Pony开发，保证安全性
* 基于Electron + Vue + Websocket的前端方案，提供跨平台的客户端操作体验

### 模块设计

* GateWay In/Out: 
  * (PUB)接受行情更新信息并广播
  * (SUB)接收交易请求，含信息查询，并处理
* DataCube:
  * (SUB)接收行情信息并记录
  * (REP)接收历史行情请求信息并返回
* Trade:
  * (SUB)接收行情信息并处理
  * (PUB)发送交易请求
* RiskManagement:
  * (SUB)接收交易请求，并监督是否合规
  * (PUB)发送交易请求，如撤单
* WEB:
  * (SUB)接收行情信息并显示
  * (PUB)发送交易请求
  * (REQ)请求历史行情数据

### Web

Web是最复杂的模块，包含了多个组件，采用Poll框架单线程管理，将会另起项目完成实现
