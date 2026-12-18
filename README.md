## Hi there 👋
# 你好，我是 wen 👋

大二，自学计算机基础。方向：**C++ 后端 → 基础架构 → AI Infra**。

不追证书，只追"能自己写出来 + 能讲清为什么"。

## 在做什么

一个从零手写的 **C++ Web 服务器**（六版迭代，每版只修一个病）：

👉 **https://github.com/wen02-16/webserver**

| 版本 | 加了什么 | 怎么验证的 |
|---|---|---|
| V1 | 阻塞 `socket/bind/listen/accept/recv/send` | 两个客户端不能同时连，`Recv-Q` 0→1 |
| V1.5 | `O_NONBLOCK` + 轮询 | 13 秒空转 2300 万次（CPU 92%） |
| V2 | `epoll` 单线程 | 一个线程同时看住 N 个 fd，CPU 0% |
| V3 | 读写缓冲区 | 半包能攒、粘包能拆、`send` 部分写不丢 |
| V4 | Reactor | `EventLoop` / `Channel` / `Acceptor` / `Connection` |
| V5 | 最小 HTTP | 浏览器打开 `127.0.0.1:8080` 能看到页面 |
| V6 | 线程池 | 慢请求不再阻塞 IO 线程 |

每一版都留了实测数据：`ss` 输出、压测日志、浏览器截图。

## 技术栈

**写过的**

- C++17：RAII、智能指针（`unique_ptr` / `shared_ptr` / `weak_ptr`）、`std::function` / lambda、`mutex` / `condition_variable` / `thread`
- Linux 系统编程：`epoll`、`eventfd`、非阻塞 IO、`epoll_ctl` 事件注册

**在学的**

- 操作系统：进程 / 线程 / 内存 / IO
- 计算机组成：存储层次、MMU 与页表、中断与 DMA
- 计算机网络：TCP 状态机、拥塞控制、HTTP 报文

## 项目里的技术笔记

仓库的 `03_文档/` 里放的是写代码时整理的笔记：六块规格书、V6 全链路调用图、C++ 语法对照表、三轮自测问答。

**做得不好的地方我也写下来了**——比如 V6 的第一版有 use-after-free，日志里打印出 `fd=-1144139595`，那个记录留在了文档里。

## 联系

- GitHub: [@wen02-16](https://github.com/wen02-16)
