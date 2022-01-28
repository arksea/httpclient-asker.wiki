- 现象：
应用长时间运行后，连接池的租用连接数发生数量级阶跃，
比如从5个左右提升到20个左右，一段时间后提升到50个左右，
直到达到最大连接数，应用崩溃。

- 原因：
httpclient-asker为了实现可配置的失败重试功能，在HttpAsyncClient的异步failed回调中，
再次调用了HttpAsyncClient发起请求，这个行为影响了连接池的正确回收。

![附bug代码](https://github.com/arksea/httpclient-asker/blob/master/docs/bug-conn-leak.png)


- 验证：
将重试次数设置为0，监控发现连接池连接数不再累积。以下是24小时监控曲线，异常的曲线因为忙着修正错误，忘记截图保存了-_-!

![监控曲线](https://github.com/arksea/httpclient-asker/blob/master/docs/log1.png)

- 修正：
在需要重试时，不再同步直接调用HttpAsyncClient发起请求，
而是将重试请求发送到Actor中异步执行。
