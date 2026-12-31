<!-- @author kongweiguang -->

<p align="center">
  <img src="assets/readme/hero.svg" width="100%" alt="Kerminal 插件市场 — 官方静态签名插件目录与上架仓库，通过 minisign 验签向 Kerminal 客户端分发多平台原生插件">
</p>

<p align="center">
  <a href="#在-kerminal-中使用">在 Kerminal 中使用</a> ·
  <a href="#已收录插件">已收录插件</a> ·
  <a href="#提交你的插件">提交你的插件</a> ·
  <a href="#签名与发布机制">签名与发布机制</a> ·
  <a href="#仓库结构">仓库结构</a> ·
  <a href="#本地开发与维护">本地开发</a>
</p>

这里是 [Kerminal](https://github.com/kongweiguang/Kerminal) 官方插件市场仓库，维护已审核插件的登记清单、分类定义与签名发布管线。Kerminal 客户端直接读取本仓库发布的静态签名目录并本地验签，无需 GitHub 登录或搜索 API。

---

## 在 Kerminal 中使用

打开 Kerminal，进入 **设置 → 扩展** 即可浏览、搜索和安装插件；安装、更新、启用、禁用与卸载均在正常重启后生效。

- **当前官方目录（`catalog-v1`）**：固定分发 [catalog.json](https://github.com/kongweiguang/Kerminal-Plugins/releases/download/catalog-v1/catalog.json) 与分离签名 [catalog.json.minisig](https://github.com/kongweiguang/Kerminal-Plugins/releases/download/catalog-v1/catalog.json.minisig)，验签公钥见 [`catalog/v1-publisher.pub`](catalog/v1-publisher.pub)。
- **不可变版本快照**：每次发布都会保留带递增序列的快照 Release（如 [`catalog-v1-6`](https://github.com/kongweiguang/Kerminal-Plugins/releases/tag/catalog-v1-6)），同时承载该版本的图标与 README 首图镜像。

> [!NOTE]
> 签名仅用于验证目录与插件包的来源和完整性。原生 Sidecar 插件以当前系统用户权限运行，**不是 OS 安全沙箱**，请只安装并启用你信任的插件。

---

## 已收录插件

| 插件 | ID | 分类 | 最新版本 | 支持平台 | 状态 |
| --- | --- | --- | --- | --- | --- |
| [局域网文件传输](https://github.com/kongweiguang/kerminal-plugin-lan-transfer) | `kongweiguang.lan-transfer` | 网络 | `0.1.8` | Windows / Linux / macOS (x64 & arm64) | 已上架（`catalog-v1`） |
| [网络扫描与诊断](https://github.com/kongweiguang/kerminal-plugin-net-scanner) | `kongweiguang.net-scanner` | 网络 | `0.1.2` | Windows / Linux / macOS (x64 & arm64) | 已上架（`catalog-v1`） |
| [本地网络服务](https://github.com/kongweiguang/kerminal-plugin-net-services) | `kongweiguang.net-services` | 网络 | `0.1.2` | Windows / Linux / macOS (x64 & arm64) | 已上架（`catalog-v1`） |
| [远程点对点传输](https://github.com/kongweiguang/kerminal-plugin-p2p-transfer) | `kongweiguang.p2p-transfer` | 网络 | `0.1.1` | Windows / Linux / macOS (x64 & arm64) | 已上架（`catalog-v1`） |
| [端口与进程排查](https://github.com/kongweiguang/kerminal-plugin-port-inspector) | `kongweiguang.port-inspector` | 网络 | `0.1.1` | Windows / Linux / macOS (x64 & arm64) | 已上架（`catalog-v1`） |
| [SSH 密钥生成器](https://github.com/kongweiguang/kerminal-plugin-ssh-keygen) | `kongweiguang.ssh-keygen` | 安全 | `0.1.2` | Windows / Linux / macOS (x64 & arm64) | 已上架（`catalog-v1`） |

---

## 提交你的插件

第三方或官方插件均在各自源码仓库独立构建并发布 `.kplugin` Release，随后向本仓库提交登记 PR 即可进入审核与签名发布流程。

### 1. 准备插件 Release

在你的插件仓库打标签并发布公开 GitHub Release，上传经 `kerminal-plugin check` 校验通过的 `.kplugin` 包：

- 纯声明式/通用包平台标识为 `any`；
- 第三方 Sidecar 插件可按需提供部分平台包，`kerminal.` 官方命名空间保留给官方维护者且须覆盖 Windows x64、Linux x64、macOS x64 与 macOS arm64 四个平台；
- 同一版本各平台包的名称、权限和 API 范围必须一致，已发布版本与资产字节不可改写。

### 2. 新增或更新登记文件

在 [`plugins/`](plugins) 下新增 `<plugin-id>.toml`（分类见 [`categories.toml`](categories.toml)），旧版本排在前面、新版本追加在末尾：

```toml
status = "published"
repository = "https://github.com/acme/kerminal-notes"
categories = ["productivity"]

[[versions]]
version = "1.0.0"
tag = "v1.0.0"
```

### 3. 本地预检并提交 PR

提交 PR 前可先运行离线格式校验与单元测试（无需联网或签名密钥）：

```powershell
python marketplace/catalog-v1.py --metadata-only
python -m unittest discover -s marketplace/tests -p 'test_*.py'
```

> 发布脚本会自动读取最新 tag 的 README（上限 1 MiB），并镜像包内图标与 README 首图（单图上限 2 MiB，仅允许可信 GitHub HTTPS 地址或不含 `.`/`..` 的仓库内相对路径；SVG 不允许脚本、样式块、外部引用或 `url(...)` 属性）。

---

## 签名与发布机制

<p align="center">
  <img src="assets/readme/publish-pipeline.svg" width="100%" alt="三阶段签名与发布管线：PR 登记校验、无密钥验包、受控签名发布">
</p>

目录发布由 [`.github/workflows/catalog-v1-publish.yml`](.github/workflows/catalog-v1-publish.yml) 承担，采用 **验证与签名分离** 的安全模型：

- **无密钥验包（`verify`）**：只持有 `contents: read` 权限，检出由管理员变量 `KERMINAL_SIGNER_SHA` 钉住的受审提交来执行验包（不执行候选 PR 中的脚本），用 `KERMINAL_SDK_REF` 对应的 CLI 校验每个 `.kplugin`、计算 SHA-256、镜像媒体，并生成绑定全部输入的回执。
- **受控签名（`sign`）**：运行在受保护的 GitHub Environment `catalog-signer` 中，先重放全部离线约束、核对单调递增序列与历史版本不可变，再加载 `KERMINAL_CATALOG_MINISIGN_KEY` 签名（私钥永不入库）。
- **快照优先与容错**：先将新目录与媒体以草稿上传至不可变快照 `catalog-v1-<sequence>`，逐字节回读比对后转正，再更新固定入口 `catalog-v1` 并回读验签。由于目录与分离签名在 GitHub API 上无法原子替换，若客户端恰好在更新间隙遇到验签失败，会保留上一份已验证缓存，稍后重试即可。

---

## 仓库结构

| 路径 | 说明 |
| --- | --- |
| `plugins/` | `catalog-v1` 插件登记清单（`<id>.toml`） |
| `categories.toml` | 插件市场分类定义（中英文） |
| `marketplace/` | 目录生成、媒体镜像、签名计划与测试脚本 |
| `catalog/` | 目录验签公钥（`v1-publisher.pub`）与说明 |

---

## 本地开发与维护

<details>
<summary>展开查看本地候选生成命令</summary>

### 本地生成未签名 `catalog-v1` 候选（供审查）

需已登录 GitHub CLI 并具备匹配版本的 `kerminal-plugin` CLI：

```powershell
python marketplace/catalog-v1.py --tool C:\path\to\kerminal-plugin.exe --sequence 1 --output .local/catalog.json
```

> 本地输出仅用于审查，不是正式目录；正式目录的 `sequence` 由发布工作流依据已验签基线单调递增。

</details>

---

## 开源协议

本仓库中的脚本与维护工具基于 **GPL-3.0-or-later** 开源，详见 [LICENSE](LICENSE)。
