# 你好，我是 wen 👋

大二，自学计算机基础。方向：**C++ 后端 → 基础架构 → AI Infra**。

不追证书，只追"能自己写出来 + 能讲清为什么"。

## 在做什么

一个从零手写的 **C++ Web 服务器**（V1→V9 迭代，每版只修一个病）：

👉 **https://github.com/wen02-16/webserver**

| 版本 | 加了什么 | 怎么验证的 |
|---|---|---|
| V1 | 阻塞 `socket/bind/listen/accept/recv/send` | 两个客户端不能同时连，`Recv-Q` 0→1 |
| V1.5 | `O_NONBLOCK` + 轮询 | 13 秒空转 2300 万次（CPU 92%） |
| V2 | `epoll` 单线程 | 一个线程同时看住 N 个 fd，CPU 0% |
| V3 | 读写缓冲区 | 半包能攒、粘包能拆、`send` 部分写不丢 |
| V4 | Reactor | `EventLoop` / `Channel` / `Acceptor` / `Connection` |
| V5 | 最小 HTTP | 浏览器打开 `127.0.0.1:8080` 能看到页面 |
| V6 | 线程池 | 3 个慢请求从 1/2/3 秒变成 1/1/1 秒 |
| V9 | SQLite + 参数化查询 | `/user?id=1` 返回真实数据；10 万行索引 `0.338 s → <1 ms` |

每一版都留了实测数据：`ss` 输出、压测日志、浏览器截图。

## 技术栈

**写过的**

- C++17：RAII、智能指针（`unique_ptr` / `shared_ptr` / `weak_ptr`）、`std::function` / lambda、`mutex` / `condition_variable` / `thread`
- Linux 系统编程：`epoll`、`eventfd`、非阻塞 IO、`epoll_ctl` 事件注册
- SQLite：C API（`prepare` / `bind` / `step` / `finalize`）、参数化查询、主键/索引、事务基础

**在学的**

- 操作系统：进程 / 线程 / 内存 / IO
- 计算机组成：存储层次、MMU 与页表、中断与 DMA
- 计算机网络：TCP 状态机、拥塞控制、HTTP 报文

## 项目里的技术笔记

仓库的 `03_文档/` 里放的是写代码时整理的笔记：六块规格书、V9 全链路调用图、数据库/索引/事务笔记、三轮自测问答。

**做得不好的地方我也写下来了**——比如 V6 第一版的 use-after-free（日志里 `fd=-1144139595`），以及 V9 多 worker 共享 SQLite 句柄、写会撞锁返回 500（没有 `busy_timeout` / 重试 / 连接池）。这些记录都留在了文档里。

## 联系

- GitHub: [@wen02-16](https://github.com/wen02-16)
