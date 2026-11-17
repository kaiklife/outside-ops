# outside-ops

**对外公开**的配置与分发包。能给外人看、能直接下载的东西放这里。

和 [home-ops](https://github.com/kaiklife/home-ops)（私有）正好相反：

| 仓库 | 方向 | 放什么 |
|------|------|--------|
| `home-ops` | 往里收 | 家里内网、服务清单、WireGuard、带凭据的配置 |
| `outside-ops` | 往外发 | 公开配置、可直接导入/下载的文件、对外脚本与包 |

## 📁 目录

| 路径 | 说明 |
|------|------|
| `shadowrocket/` | Shadowrocket 分流配置（iOS，可从 raw URL 直接导入） |

## 🚀 快速取用

Shadowrocket 配置（分流逻辑 + 已含 Discord 规则）：

```
https://raw.githubusercontent.com/kaiklife/outside-ops/main/shadowrocket/paoluzx.conf
```

Shadowrocket → 右上角 `+` → **从 URL 添加配置** → 粘贴上面的地址 → 下载 → 启用。
配置里的 `update-url` 已指向同一地址，以后这里一 push，客户端下拉即可自动更新。

详细说明见 [shadowrocket/README.md](shadowrocket/README.md)。

## ⚠️ 本仓库的两条硬规矩

1. **不放凭据。** 订阅 token、节点密钥、API key、内网 IP、WireGuard 私钥、任何带密码的配置文件，一律不进这里。要备份这类东西去 `home-ops`（私有）。
2. **二进制不进 git。** apk / ipa / dmg / zip 等安装包走 **Release 附件**，仓库里只留一行下载链接。理由：git 会永久膨胀，GitHub 单文件超 100MB 直接拒收，仓库超 1GB 会告警。