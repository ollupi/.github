[![Ollupi（欧噜比）](https://raw.githubusercontent.com/ollupi/.github/main/profile/ollupi.png)](https://ollupi.app/zh/)

**Ollupi（欧噜比）是面向高并发和分布式场景的开源 Go Agent 框架。** 你可以用它为大量用户托管个人 Agent，也可以在 Mac 上本地运行。

### 构建多用户 Agent 服务

- **高并发调度**。同一分片内的用户共享执行池。会话等待模型返回或用户审批时，会让出执行槽位，其他任务可以继续运行。
- **分布式部署**。路由层按用户将请求转发到对应分片。分片进程故障后，备用进程可在取得租约后接管分片，从持久化状态恢复会话。

[Go 源码](https://github.com/ollupi/ollupi) · [架构设计](https://ollupi.app/zh/architecture/) · [分片部署](https://ollupi.app/zh/integrate/deploy) · [性能评测](https://ollupi.app/zh/eval/)

### Mac 上开始，iPhone 上跟进

Mac 版自带本地引擎。要在 iPhone 上查看进度、批准改动或继续对话，两端需用同一身份连接同一台服务器。

[Mac 下载](https://github.com/ollupi/ollupi-desktop/releases/latest) · [使用指南](https://ollupi.app/zh/app/) · [iPhone 自签](https://ollupi.app/zh/iphone/)

---

**核心仓库**　[Go 引擎](https://github.com/ollupi/ollupi) · [桌面端](https://github.com/ollupi/ollupi-desktop) · [iOS](https://github.com/ollupi/ollupi-ios) · [文档](https://github.com/ollupi/ollupi-docs)
