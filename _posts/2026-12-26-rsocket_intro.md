---
title: "RSocket：一种流式长连接协议"
date: 2026-12-26
categories: [网络]
tags: [RSocket, gRPC, 流式协议]
---

## 1. RSocket 是什么

**[RSocket](https://rsocket.io/)** 是一种应用层协议，它的初衷是把Reactive Streams的语义应用在网络协议中，提供了Request-Response、Fire-and-Forget、Request-Stream、Request-Channel四种交互模式，以及反向调用、应用层流控、多路复用等机制。

在我看来，它最大的特点是**流式**、**长连接**、**反向调用**（Server 可主动向 Client 发起 RPC 请求）。**流式**便于对接 AI 业务的流式输出；**长连接**加**反向调用**，服务端就能随时调用客户端接口，而不必等设备上报。  

### 1.1 协议交互模式

RSocket 中，**每次调用对应一条独立的流（stream）**，同一条连接可以同时承载多条流。四种交互模式规定了同一条流内的请求和响应条数：

| 模式 | 方向 | 请求 | 响应 | 典型场景 |
|---|---|---|---|---|
| Request-Response | 单向 | 1 | 1 | 查天气、查余额：问一次，答一次 |
| Fire-and-Forget | 单向 | 1 | 0 | 上报日志、发心跳：发出去就不等回音 |
| Request-Stream | 单向 | 1 | N | AI 逐字播报、行情推送：问一次，答一串 |
| Request-Channel | 双向 | N | N | 语音对话、聊天室：两边你一句我一句 |

>这里的「方向」指的是单次交互内数据的流向，和「反向调用」是两个不同的维度，「反向调用」指的是两端都能主动发起新请求，上面任意一种交互模式都可以由服务端主动发起。

#### 1.1.1 Request-Response

Request-Response是最常见的一种交互模式，发出一个请求，收到一个响应。协议层面它仍然是一个流，即「长度为 1 的响应流」。

![Request-Response：一个请求换一个响应](/assets/images/2026-12-26-rsocket_intro/model_request_response.svg)

对应的伪代码示例如下：

```text
// Request-Response 请求端：结果回调只触发一次，成功或失败
requestResponse(request, (response, error) => {
    if (error) {
        处理失败(error)
    } else {
        处理响应(response)
    }
})
```

```text
// Request-Response 响应端：收一个请求，回一个响应
handleRequestResponse(request) {
    return 处理请求(request)
}
```

#### 1.1.2 Fire-and-Forget

Fire-and-Forget是Request-Response的简化版。它只有请求没有响应，适用于允许丢失的场景。

![Fire-and-Forget：只发不收](/assets/images/2026-12-26-rsocket_intro/model_fire_and_forget.svg)

对应的伪代码示例如下：

```text
// Fire-and-Forget 请求端：只有请求，没有响应
fireAndForget(request)
```

```text
// Fire-and-Forget 响应端：只收请求，不回响应
handleFireAndForget(request) {
    处理请求(request)
}
```

#### 1.1.3 Request-Stream

Request-Stream是单向流式接口，一次请求，返回多个有序响应。

![Request-Stream：一次请求，N 条响应逐个流回](/assets/images/2026-12-26-rsocket_intro/model_request_stream.svg)

这种形态与大模型的 token 流很匹配（官方FAQ给的例子是持续接收聊天室消息，如果当时有AI，估计也就轮不到聊天室了）。伪代码示例如下：

```text
// Request-Stream 请求端：一个请求多个响应，onData 逐条触发
requestStream(request, {
    onData(response) {
        处理一条(response)
    },
    onComplete() {
        全部收完()
    },
    onError(error) {
        处理失败(error)
    }
})
```

```text
// Request-Stream 响应端：收一个请求，逐条发响应
handleRequestStream(request, sender) {
    for (item in 结果列表(request)) {
        sender.sendOne(item)
    }
    sender.sendComplete()
}
```

#### 1.1.4 Request-Channel

Request-Channel是双向流式接口，两个方向各自独立。用官方给的一个例子说明它的使用场景：

1. 客户端请求订阅，服务端先发一批当前状态（snapshot）
2. 之后状态有变化，服务端只推增量（delta）
3. 客户端随时发新消息来增删订阅条件

![Request-Channel：两个方向各自独立，可随时改订阅条件](/assets/images/2026-12-26-rsocket_intro/model_request_channel.svg)

```text
// Request-Channel 请求端：双向流，两个方向各自独立
requestChannel(请求流, {
    onData(response) {
        处理一条(response)
    },
    onComplete() {
        对端发完()
    },
    onError(error) {
        处理失败(error)
    }
})
```

```text
// Request-Channel 响应端：边收对端流，边发自己的流
handleRequestChannel(对端流, sender) {
    对端流.onData(request) {
        处理一条(request)
    }
    for (item in 本端流()) {
        sender.sendOne(item)
    }
    sender.sendComplete()
}
```

### 1.2 反向调用

反向调用是指服务端能主动调用客户端，这种特性并不常见，比如HTTP请求只能Client发起请求，Server响应，而不能反过来。但在RSocket中，连接双方都能主动发起请求。这种特性很有用，比如Server要获取Client的状态信息，常规做法是Client定期上报，在RSocket中Server就可以主动去取。

RSocket中Client/Server只在最初建立传输层链路(如TCP)的时候有区别，Client主动发起请求建立TCP连接，然后在TCP基础上建立RSocket层面的连接。在此之后，Client和Server就是对等的了，二者都包含requester和responder两个角色，其中requester负责发起请求，responder负责响应。相关流程如下图所示：

![Server 在 Client 建立的连接上发起 Request-Response](/assets/images/2026-12-26-rsocket_intro/server_initiated_request_response.svg)

上图是 Server 主动发起的一次调用。在 rsocket-java 里，Server 用 `sendingSocket` 发起请求，Client 在自己的 `acceptor` 里提供处理方法。下面的示例也保留了 Client 发起调用的代码，两次调用走的是同一条传输层连接：

```java
// Server：主动发起方。sendingSocket 是向对端(client)发请求的句柄
RSocketServer.create((setup, sendingSocket) -> {
    sendingSocket.requestResponse(DefaultPayload.create("request from server"))
        .doOnNext(p -> System.out.println("[server] get response from client: " + p.getDataUtf8()))
        .subscribe();
    // 本端 responder：处理 client 正向发来的请求
    return Mono.just(new RSocket() {
        @Override
        public Mono<Payload> requestResponse(Payload p) {
            return Mono.just(DefaultPayload.create("response to client"));
        }
    });
})
.bind(TcpServerTransport.create(7878))
.block()
.onClose()
.block();
```

```java
// Client：被反向调用方。acceptor 提供 responder 接住 server 的反向请求
RSocket client = RSocketConnector.create()
    .acceptor((setup, sendingSocket) -> Mono.just(new RSocket() {
        @Override
        public Mono<Payload> requestResponse(Payload p) {
            return Mono.just(DefaultPayload.create("response to server"));
        }
    }))
    .connect(TcpClientTransport.create("localhost", 7878))
    .block();
// client 也可正向调用 server
client.requestResponse(DefaultPayload.create("request from client")).block();
client.dispose();
```

### 1.3 路由分发（寻址）机制

RSocket可以在一条连接上承载多条流（Stream），支持并发调用，每条流的消息收发、流控和终止互不干扰。

RSocket中请求Payload可以同时携带业务数据（Data）和元数据（Metadata）。路由元数据（Routing Metadata）是 Metadata 的一种，用于携带路由信息：发起方把路由信息放在这里，接收方解析后把请求交给对应的业务处理。

以查询杭州天气为例，接收方根据 `weather.query` 把请求交给天气查询模块，不必先解析 Data；天气查询模块再从Data中读取城市参数。

- **Routing Metadata**：`weather.query`。
- **Data**：`{"city":"杭州"}`。

---

## 2. RSocket 在端云通信中的一种落地场景

我们看一个基于RSocket的端云通信架构，如下图所示：
- 端侧App统一注册到端侧Broker
- 云端服务统一注册到云端Broker
- 端和云的通信通过双方的Broker路由中转，路由依据就是1.3节介绍的Routing Metadata
- 双向性：端侧App不仅可以调用云端服务，也可以作为端侧服务，供云端调用（比如车厂的远程诊断功能）

以端侧App调用云端服务为例，数据流向是：端侧App --> 端侧Broker --> 云端Broker --> 云端服务

![基于RSocket的端云通信架构](/assets/images/2026-12-26-rsocket_intro/vehicle_broker_architecture.svg)

---

## 3. 与gRPC的对比

在协议形态上，gRPC与RSocket最接近，都支持长连接、流式和双向通信，而且交互模式也很像，下图是二者的对比，主要体现在以下几个方面：
- 主流的底层传输协议都是TCP（不同场景下可能有不同的传输层适配，比如gRPC的BinderChannel、RSocket over WebSocket）
- 再往上就出现了差异，gRPC复用HTTP/2的生态，在其上构建自己的协议，而RSocket直接在TCP上自建协议；这使得gRPC可以沿用HTTP/2的framing、流控、多路复用等特性，而对于RSocket，这些都需要自行定义实现
- gRPC提供了基于Protocol Buffers的接口层语义，简化了开发者的使用，而RSocket则没有
- 虽然二者都支持双向通信，但gRPC中调用发起权总是在Client端，也就是说Server端无法主动调用Client，而RSocket则无此限制；比如在RSocket中，Server可以主动调用Client的RequestResponse，但在gRPC中，需要Client先向Server主动发起一个双向流调用，并维持该流，之后Server才能在此基础上发数据给Client，相关请求、响应的关联也需要使用者自己维护，这一点确实不如RSocket方便

![gRPC 与 RSocket对比](/assets/images/2026-12-26-rsocket_intro/grpc_rsocket_route_comparison.svg)

---

## 4. RSocket 的宿命：从 ReactiveSocket 到逐渐沉寂

RSocket的发展历程如下：
- 2015年：RSocket由ReactiveSocket起步，初衷是把Reactive Streams的思想应用到网络通信中
- 2018–2020年：RSocket核心作者创办的Netifi公司把RSocket用于Proteus平台的服务间通信
- 2019年：Spring Framework 5.2和Spring Boot 2.2发布，加入RSocket支持；阿里也在同年开源了RSocket Broker
- 2020年：Java实现rsocket-java发布1.0.0正式版
- 2020年以后：Netifi的Proteus产品线停止维护，其对RSocket的投入也随之中断
- 2021年以后：C++实现rsocket-cpp分支再无新提交
- 2023年以后：RSocket协议规范的仓库没有新提交
- 2024年：阿里的RSocket Broker支撑的业务发生调整，最终宣布归档，推荐的社区后继项目rsocket-broker随后也停止维护，阿里对RSocket的投入随之中断
- 2025年初：rsocket-java在发布1.1.5后再无新提交，维护随之停滞
- 截至2026年12月，仅Go、Python等社区实现仍有零星维护

就这样，RSocket基本淡出了人们的视野，或者说压根就没有进入过主流叙事。  
总体来看，RSocket协议设计还是不错的，只是实际落地项目先后终止，生态没能持续繁荣，最终归于沉寂。  
不过，RSocket在我司还承载着一些业务并独立演进，也算是留了一点火种吧。

你有遇到过一些小而美的协议/项目吗？欢迎评论区留言分享。

