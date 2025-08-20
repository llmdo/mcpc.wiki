## 架构概览

本库提供了一个 **MCP Client**，支持三种传输层：

- **SSETransport**（Server-Sent Events）
- **WebSocketTransport**（WebSocket）
- **StdioTransport**（stdio）

上层通过 **MCPClient** 发送 JSON-RPC 请求 / 通知，内部自动处理：

- 请求 ID 管理
- 响应分发
- Pending 清理（断线 / 超时）
- 自动重连（由 Transport 层负责）
- Hook（调试和指标采集）

------

## Transport 接口

传输层抽象：

```go
type Transport interface {
    Send(ctx context.Context, payload []byte) error
    Recv() <-chan []byte
    Close() error
    IsConnected() bool
}
```

你可以自由实现自己的传输方式（例如 Unix socket）。

------

## DialOptions

配置选项：

```go
type DialOptions struct {
	// 通用
	Headers        http.Header
	AuthToken      string        // 可选：Bearer
	RequestTimeout time.Duration // 每次调用的默认超时

	// 心跳（WS）
	PingInterval time.Duration
	PongWait     time.Duration

	// 回调（已有）
	OnDisconnected func(error)
	OnReconnected  func()

	// New hooks
	OnMessage          func([]byte)                             // 每条收到的消息（transport 层）
	OnReconnectAttempt func(attempt int, backoff time.Duration) // 每次尝试重连时触发（用于 metrics / debug）

	// TLS / Transport
	InsecureSkipVerify bool

	// SSE: 分离的发送与事件流地址
	SSEEventsURL string // e.g. http(s)://host/mcp/events

	// HTTPClient（可注入自定义传输/代理）
	HTTPClient *http.Client

	// 重试
	MaxRetries int

	// 重连策略
	ReconnectInitialBackoff time.Duration // e.g. 500ms
	ReconnectMaxBackoff     time.Duration // e.g. 10s

	// 上下文
	CancelCtx context.Context

	// 失败重试次数
	PingFailureThreshold int
}
```

- **RequestTimeout**：如果调用没有显式 deadline，会默认套上。
- **CancelCtx**：用于强制终止 transport 的重连逻辑（可选）。
  - 不传则默认 `context.Background()`，不会打断重连。
  - 传入 `ctx, cancel := context.WithCancel(context.Background())` 后，可以手动 `cancel()` 来终止。

------

## MCPClient

构造：

```go
client := mcpc.NewMCPClient(transport, &mcpc.DialOptions{}, &mcpc.ClientHooks{})
```

主要方法：

- **Call(ctx, method, params)** → `(*RPCResponse, error)`
- **Notify(ctx, method, params)** → `error`
- **CallBatch(ctx, batch []RPCRequest)** → `([]RPCResponse, error)`
- **SetNotificationHandler(cb NotificationHandler)** → 注册 Notification 回调
- **Close()** → 关闭连接并清理资源
- **IsConnected() bool** → 当前传输层是否已连通

------

## Hook 调试

通过 `ClientHooks` 可以捕获关键事件：

```go
type ClientHooks struct {
    OnSend       func(id, method string)
    OnResponse   func(id string, err *RPCError)
    OnNotify     func(method string)
    OnDisconnect func(temporary bool) // 临时断线 / 永久关闭
}
```

DialOptions 中On开头的hook函数用于传输层，ClientHooks 用于应用层

------

## Context 控制

- **请求级别超时**：
   如果 `ctx` 没有 deadline，会套上 `DialOptions.RequestTimeout`。
- **Transport CancelCtx**：
   控制 **重连逻辑**，例如强制退出时 `cancel()`。