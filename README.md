# Remote Assist Relay

English | [简体中文](README.zh-CN.md)

The relay server for [Remote Assist Tool](https://github.com/kegechen/remote-assist-tool) — a command-line remote assistance tool.
The relay issues assist codes, pairs sessions, forwards the encrypted tool channel, and helps with NAT traversal.
It is a trust boundary: whoever runs the relay can derive the session key of the tool channel, so run your own if you care about that.

> **This repository contains no source code.** The relay is built from the source in
> [kegechen/remote-assist-tool](https://github.com/kegechen/remote-assist-tool)
> (packages `cmd/relay`, `internal/relay/...`, `pkg/relayext`), and this repository only
> builds and publishes the binaries. Issues, pull requests and source changes belong to the main repository.

## Download

Grab the asset for your platform from the [latest release](https://github.com/kegechen/remote-assist-relay/releases/latest):

| Platform | amd64 | arm64 |
|---|---|---|
| Windows | `remote-assist-relay-windows-amd64.exe` | `remote-assist-relay-windows-arm64.exe` |
| Linux | `remote-assist-relay-linux-amd64` | `remote-assist-relay-linux-arm64` |
| macOS | `remote-assist-relay-darwin-amd64` | `remote-assist-relay-darwin-arm64` |

Release tags match the client release of the same name in the main repository, so
`v1.7.0` here is the relay built from the `v1.7.0` source tag there.

Verify the download against `SHA256SUMS` from the same release:

```bash
curl -fLO https://github.com/kegechen/remote-assist-relay/releases/latest/download/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing   # macOS: shasum -a 256 -c SHA256SUMS --ignore-missing
```

`SHA256SUMS` and the binary travel over the same HTTPS connection from the same release, so it
protects against a truncated or swapped download in transit, not against the release itself being
replaced. The project does not sign its releases yet.

## Quick start

Run the relay on a machine reachable from both ends, open TCP 8443, and point both sides at it:

```bash
# self-signed certificate is generated on first start
./remote-assist-relay-linux-amd64 run --listen :8443 --cert certs/server.crt --key certs/server.key

# on both ends
remote share --server relay.example.com:8443
remote help  --server relay.example.com:8443 --code <code>
```

Install it as a service (Windows):

```powershell
remote-assist-relay-windows-amd64.exe service install
remote-assist-relay-windows-amd64.exe service start
remote-assist-relay-windows-amd64.exe service status
```

To join the official node list so that automatic-mode clients can select your relay, follow the
[deployment guide](https://github.com/kegechen/remote-assist-tool/blob/master/docs/DEPLOYMENT.md#节点模式加入节点列表) (Chinese).

## Documentation

- Client, MCP setup and full option reference: [kegechen/remote-assist-tool](https://github.com/kegechen/remote-assist-tool)
- Deployment, node enrollment, hardening: [docs/DEPLOYMENT.md](https://github.com/kegechen/remote-assist-tool/blob/master/docs/DEPLOYMENT.md)
- Relay rate limits: [docs/RELAY_LIMITS.md](https://github.com/kegechen/remote-assist-tool/blob/master/docs/RELAY_LIMITS.md)
- Windows relay service: [docs/WINDOWS_RELAY_SERVICE.md](https://github.com/kegechen/remote-assist-tool/blob/master/docs/WINDOWS_RELAY_SERVICE.md)

## License

[MIT](LICENSE), same as the main repository.
