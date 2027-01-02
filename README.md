<p align="center"><img src="docs/site/assets/logo.png" width="96" height="96" alt="Tower"></p>

<h1 align="center">Tower</h1>

<p align="center"><strong>OpenWrt 配置工作台：整理订阅与节点，选择分流规则，导出给 OpenClash / Nikki / Clashoo / Momo / dae / Honk。</strong></p>

<p align="center"><a href="README_en.md">English</a> · 中文</p>

<div align="center">
  <a href="https://github.com/kenzok8/openwrt-tower/releases"><img alt="Release" src="https://img.shields.io/github/v/release/kenzok8/openwrt-tower?style=flat-square&label=release"></a>
  <a href="https://github.com/kenzok8/openwrt-tower/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/kenzok8/openwrt-tower/total?style=flat-square&label=downloads"></a>
  <a href="https://github.com/kenzok8/openwrt-tower/commits/main"><img alt="Last commit" src="https://img.shields.io/github/last-commit/kenzok8/openwrt-tower/main?style=flat-square"></a>
  <a href="https://github.com/kenzok8/openwrt-tower/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/kenzok8/openwrt-tower?style=flat-square"></a>
  <a href="https://github.com/kenzok8/openwrt-tower/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/kenzok8/openwrt-tower?style=flat-square"></a>
  <a href="https://t.me/kenzok8_op"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-%E4%BA%A4%E6%B5%81%E7%BE%A4-26A5E4?style=flat-square&logo=telegram&logoColor=white"></a>
</div>

---

> Tower 是路由器上的配置工作台，它负责整理订阅和自有节点、选择分流规则、生成客户端可导入的配置；现阶段做适配 OpenClash、Nikki、Clashoo、Momo、dae、Honk 等插件。
>
> 本项目是「酱紫表 Tower」的 OpenWrt 适配版，由 kenzok8 维护，并非原版官方项目。订阅凭据与节点密码只保存在你的路由器上，不会送往在线转换服务。
>
> 文档站：<https://kenzok8.github.io/openwrt-tower/>（内容源在 [`docs/site/`](docs/site/)）

---

## 界面预览

<details open>
<summary><b>Desktop Screenshots</b></summary>
<br>
<table>
<tr>
<td align="center"><b>订阅管理</b><br><img width="400" src="https://raw.githubusercontent.com/kenzok8/kenzok8/main/screenshot/tower/subscriptions-redacted.png"></td>
<td align="center"><b>规则方案</b><br><img width="400" src="https://raw.githubusercontent.com/kenzok8/kenzok8/main/screenshot/tower/rules-presets.png"></td>
</tr>
<tr>
<td align="center"><b>导入规则</b><br><img width="400" src="https://raw.githubusercontent.com/kenzok8/kenzok8/main/screenshot/tower/rules-import.png"></td>
<td align="center"><b>生成配置</b><br><img width="400" src="https://raw.githubusercontent.com/kenzok8/kenzok8/main/screenshot/tower/export-redacted.png"></td>
</tr>
</table>
<br>
</details>

---

## 功能

**订阅与节点**
- 管理多个订阅和自有节点，查看机场流量与到期，更新订阅，编辑或删除自有节点
- 按订阅来源、协议或单个节点勾选，机场节点与自建节点可组合导出

**规则方案**
- 内置 ACL4SSR、Self-Configuration、kenzok8 方案，也可给自定义 Clash YAML、subconverter `.ini`、Surge 配置命名后导入
- 导入规则方案不会导入节点；网络可用时可手动刷新远程规则缓存

**导出**
- 生成 Mihomo YAML、Surge / Shadowrocket 配置、sing-box JSON、dae / Honk 配置（Kenzo 模板），以及单独的节点链接，可预览、复制或下载
- 为同一路由器上的插件提供本机订阅地址（仅监听 `127.0.0.1`）

### 导出边界

| 目标 | 导出内容 | 需要注意 |
|---|---|---|
| OpenClash、Nikki、Clashoo（Mihomo） | Mihomo YAML | 导入后仍需目标插件校验配置与日志 |
| Clashoo（sing-box）、Momo | sing-box JSON，默认分流 | Tower 规则方案尚不能等价转成 sing-box 分流；Momo 还需按运行模式调整入站 |
| daede、Honk | 完整 dae 配置（Kenzo 模板） | 导入前确认模板里的接口名与你的设备一致；Honk 不支持 SSR |

只认 http(s) 订阅地址的 dae 系插件，也可以用本机节点订阅 `http://127.0.0.1:7443/daesub/v1/<tag>`。

---

## 使用

1. 安装 `tower` 和 `luci-app-tower`，打开 LuCI「服务 → Tower」
2. 添加订阅或粘贴节点链接，按需筛选与勾选，选好规则方案
3. 在「导出」选客户端、节点和规则，生成后先看预览与兼容提示，再复制或下载到目标插件校验

---

## 安装

### 一键安装

在 OpenWrt / ImmortalWrt 路由器上以 `root` 执行。脚本接入现有的 [dllkids 软件源](https://down.dllkids.xyz/openwrt-feed/)，再通过 `apk`（25.12）或 `opkg`（24.10）安装 `tower` 与 `luci-app-tower`：

```sh
wget -O - https://raw.githubusercontent.com/kenzok8/openwrt-tower/main/scripts/install.sh | sh
```

已接入该软件源时，也可以运行 `apk update && apk add tower luci-app-tower`，或在 24.10 上运行 `opkg update && opkg install tower luci-app-tower`。

### Release 手动安装

从 [Releases](https://github.com/kenzok8/openwrt-tower/releases) 下载与你的系统版本、架构匹配的 `tower` 与 `luci-app-tower` 两个包。24.10 使用 IPK，25.12 使用 APK；Release APK 未签名，手动安装需使用 `apk add --allow-untrusted`。已有可信软件源的设备，优先通过软件源安装。

安装或升级前请备份 `/etc/config/tower` 和 `/etc/tower/`。

<details>
<summary><b>SDK 自行编译</b></summary>

作为 `src-link` feed 接入已装好 Go 编译环境的 OpenWrt / ImmortalWrt SDK 或 Buildroot：

```sh
echo 'src-link tower /absolute/path/to/openwrt-tower' >> feeds.conf
./scripts/feeds update -a
./scripts/feeds install -p tower tower luci-app-tower
make package/tower/compile V=s
make package/luci-app-tower/compile V=s
```

</details>

### 卸载

```sh
apk del luci-app-tower tower        # 25.12
opkg remove luci-app-tower tower    # 24.10
```

卸载不会删除 `/etc/tower/`，确认不再使用后手动删除。

---

## 依赖

| 包名 | 说明 |
| :--- | :--- |
| `ca-bundle` | CA 证书包，拉取订阅与远程规则时做 HTTPS 证书校验 |
| `tower` | Go 后端；`luci-app-tower` 的 rpcd 后端通过子进程调用 `/usr/bin/tower` |

LuCI 运行基础（`luci-base` 等）由 `luci.mk` 自动带入，不在包 Makefile 里单列。完整依赖见 `tower/Makefile` 与 `luci-app-tower/Makefile`。

---

## 开发

在 `tower/` 下运行：

```sh
go test ./...
go vet ./...
go build ./cmd/tower
```

---

## 系统要求

- ImmortalWrt SDK 24.10：23 个架构通过交叉编译；SDK 25.12：22 个架构通过交叉编译（不含 `mips_4kec`）
- 252 真机仅验证 x86_64 的 25.12；其他架构目前是编译验证，不代表逐设备运行验证

---

## 隐私

Tower 的私有状态位于 `/etc/tower/tower.json`，远程规则缓存位于 `/etc/tower/rule-cache/`。本仓库只提交程序、LuCI 页面与公开内置规则，不含真实订阅或测试设备配置。第三方来源与许可见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

---

## 致谢

- [pengchujin/tower](https://github.com/pengchujin/tower) — 原版「塔台 Tower」，感谢「酱紫表」开放产品思路与代码

## 许可证

本项目采用 [MIT 许可证](LICENSE)。
