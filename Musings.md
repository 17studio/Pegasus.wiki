### 项目起源

本项目受 [vnpy](https://github.com/vnpy/vnpy) 和 [ponylang](https://github.com/ponylang/ponyc) 启发。目标是开发一个低延时、安全、扩展性好、易用性强的交易平台。我希望通过该项目，锻炼和体现对量化技术平台的理解。

### 技术要点

* 软件实现，实时性操作系统提供低延时响应
* 基于高性能IPC的松耦合架构
  - https://github.com/zhiyuan2007/IPC-performance-compare
  - http://stackoverflow.com/questions/2635272/fastest-low-latency-method-for-inter-process-communication-between-java-and-c
  - https://github.com/rigtorp/ipc-bench
  - https://www.zhihu.com/question/25303706
  - http://nanomsg.org/documentation-zeromq.html
* 业务逻辑采用Pony开发，保证安全性
* 基于Electron + Vue + Websocket的前端方案，提供跨平台的客户端操作体验