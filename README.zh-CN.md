# Remote Assist Relay

[English](README.md) | 简体中文

[Remote Assist Tool](https://github.com/kegechen/remote-assist-tool)（命令行远程协助工具）的中转服务器。
relay 负责签发协助码、配对会话、转发加密的工具通道，并协助 NAT 穿透。
它是信任边界：运行 relay 的人能推导出工具通道的会话密钥，在意这一点就自己部署。

> **本仓库不含源码。** relay 由 [kegechen/remote-assist-tool](https://github.com/kegechen/remote-assist-tool)
> 的源码（`cmd/relay`、`internal/relay/...`、`pkg/relayext`）构建，本仓库只负责编译并发布产物。
> Issue、PR、源码改动都请提到主仓库。

## 下载

从[最新 Release](https://github.com/kegechen/remote-assist-relay/releases/latest) 取对应平台的产物：

| 平台 | amd64 | arm64 |
|---|---|---|
| Windows | `remote-assist-relay-windows-amd64.exe` | `remote-assist-relay-windows-arm64.exe` |
| Linux | `remote-assist-relay-linux-amd64` | `remote-assist-relay-linux-arm64` |
| macOS | `remote-assist-relay-darwin-amd64` | `remote-assist-relay-darwin-arm64` |

Release tag 与主仓库的同名客户端 Release 一致：这里的 `v1.7.0` 就是主仓库 `v1.7.0` 源码 tag 编出的 relay。

用同一个 Release 的 `SHA256SUMS` 核对下载：

```bash
curl -fLO https://github.com/kegechen/remote-assist-relay/releases/latest/download/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing   # macOS: shasum -a 256 -c SHA256SUMS --ignore-missing
```

`SHA256SUMS` 和二进制来自同一个 Release、走同一条 HTTPS，所以它挡的是"下到的东西不完整/被中途换掉"，
而不是"Release 本身被换掉"。本项目暂未提供签名。

## 快速开始

在一台两端都能访问的机器上运行 relay，放行 TCP 8443，两端都指向它：

```bash
# 首次启动会自动生成自签证书
./remote-assist-relay-linux-amd64 run --listen :8443 --cert certs/server.crt --key certs/server.key

# 两端
remote share --server relay.example.com:8443
remote help  --server relay.example.com:8443 --code <协助码>
```

装成 Windows 服务：

```powershell
remote-assist-relay-windows-amd64.exe service install
remote-assist-relay-windows-amd64.exe service start
remote-assist-relay-windows-amd64.exe service status
```

想让自建 relay 进官方节点列表、被自动模式选中，按
[部署说明](https://github.com/kegechen/remote-assist-tool/blob/master/docs/DEPLOYMENT.md#节点模式加入节点列表) 申请入网。

## 文档

- 客户端、MCP 接入与完整参数说明：[kegechen/remote-assist-tool](https://github.com/kegechen/remote-assist-tool)
- 部署、节点入网、加固：[docs/DEPLOYMENT.md](https://github.com/kegechen/remote-assist-tool/blob/master/docs/DEPLOYMENT.md)
- relay 限流：[docs/RELAY_LIMITS.md](https://github.com/kegechen/remote-assist-tool/blob/master/docs/RELAY_LIMITS.md)
- Windows relay 服务：[docs/WINDOWS_RELAY_SERVICE.md](https://github.com/kegechen/remote-assist-tool/blob/master/docs/WINDOWS_RELAY_SERVICE.md)

## 许可证

[MIT](LICENSE)，与主仓库一致。
