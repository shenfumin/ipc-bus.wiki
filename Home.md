# 设计目标
1：实现publish/subscibe通信模型，只和类型产生耦合，调用者不用关心具体发给谁了，类型就是目标。订阅该类型的也不用关心谁发过来，只用订阅该类型。
同时抽象IPC层的调用和序列化的调用，方便更换上述库。
接口：
`api1：template <typename T> int subscribe(std::function<void(const T &)> callback)`
`api2：template <typename T> bool publish(T event)`
目前就是使用ipc的push到同一个总线上，然后所有的监听者都能唤醒。 这个目前已经实现。
2：request/response调用模型，同样用户只用关心类型。实现的点对点通信,支持timeout.
谁在订阅该类型呢， service provider  注册的时候进行广播，告诉自己注册了该类型，
如果有多个人注册了该类型呢？ 注册者需要报错，说明已经有人提供该服务了。

同步request和异步request类型。
//同步调用，
接口声明：
`template <typename Req, typename Resp> Resp request(Req req) //同步调用，`
使用例子：
定义
`struct Request_t {int req} ;`
`struct Response_t {int req;}`
`Request_t  req = {1};`
`auto resp = IpcBus.instance().request(req); //用户不用关心对应的对应的service在哪里，ipcbus来维护这样的对应的关系，
`
和publish差不多，只是先找到对应的busname然后send。 send完之后，就启动一个线程等待，收到回复后，然后返回response。反之触发timeout。
//异步调用
接口声明：
`template <typename Req, typename Resp> void request(Req req).then(std::function<void(const Resp&)>, [OnError&& g](std::function<void(const RespTimeout&)>));`
使用例子：
`IpcBus.instance().request(req).then(`
`[](const Response_t& resp){`

`},`
`[](const RespTimeout& resp){`

`}`
`);`
service provider调用方
`template <typename Req, typename Resp> int subscribe(std::function<Resp(const Req&)> callback)`
`IpcBus.instance().subscribe([](const Request_t&r){`
`Response_t resp;`
`return resp;`
`});`

支持多线程和多进程publish和subscribe
支持多进程request

问题点：
1：request需要在多个线程中使用，那么前面只使用类型的耦合的事情，必须添加一个reqid。根据reqid来区分


