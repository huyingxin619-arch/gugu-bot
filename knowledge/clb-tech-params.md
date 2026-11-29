# CLB（负载均衡连接层）技术参数

> 2026-11-25 小胡向陈鹤鸣请教，用于异常流量新方向研究

## 核心参数

- **connection 严格对应客户端-CLB 的 TCP 连接**
- keepalive_timeout = 75s
- keepalive_requests = 100（HTTP/2 不生效）
- HTTP/3 七层不支持
- 建议去重 key 用 SOURCE + connection

## IPv4 访问日志

- 非同源 CLB 已开启访问日志到 CLS，保存 3 天
- 默认含 source + connection 字段
- IPv6 未开启（截至 2026-11-25）

## 用途

异常流量研究：通过 connection 维度分析请求模式，识别非正常流量特征
