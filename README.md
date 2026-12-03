<p align="center">
  <img src="./assets/header-card.svg" alt="iwen (@iwen-conf) — Systems Engineer, Founder of Banyan Studio, Photographer" width="100%" />
</p>

<p align="center">
  <a href="https://blog.iluwen.cn/"><img src="https://img.shields.io/badge/个人主站-blog.iluwen.cn-1d1d1f?style=flat-square" alt="Personal Site" /></a>
  <a href="https://blog.iluwen.cn/about"><img src="https://img.shields.io/badge/关于我-About_%26_Now-374151?style=flat-square" alt="About" /></a>
  <a href="https://album.iluwen.cn/"><img src="https://img.shields.io/badge/摄影画册-album.iluwen.cn-0f172a?style=flat-square" alt="Photography" /></a>
  <a href="https://www.iluwen.cn/"><img src="https://img.shields.io/badge/小榕树工作室-www.iluwen.cn-1f6f54?style=flat-square" alt="Banyan Studio" /></a>
  <a href="https://authgebra.iluwen.cn/#sandbox"><img src="https://img.shields.io/badge/⚡_Rust_WASM_沙箱-Authgebra-059669?style=flat-square" alt="Authgebra WASM Sandbox" /></a>
  <a href="https://docs.iluwen.cn/"><img src="https://img.shields.io/badge/文档中心-docs.iluwen.cn-1877f2?style=flat-square" alt="Docs" /></a>
</p>

---

### 关于我 · About

你好，我是 **iwen**——底层系统工程师、[**小榕树信息技术服务工作室（Banyan Studio）**](https://www.iluwen.cn/) 主理人，也是一名长期记录高原与城市日常的摄影创作者。

- **向下扎根**：专注 Rust（`forbid(unsafe_code)`）与 Go 1.26 显式分层系统（零 `reflect`、零裸类型断言），把复杂计算与确定性收敛在底层内核。
- **私有化与零运维**：公开阵地 100% 跑在 Cloudflare 边缘，商业软件以单二进制 / Docker Compose / 懒猫微服 LPK + 离线 Ed25519 许可证交付。
- **向上留白**：写代码和按快门遵循同一套纪律——删去多余噪音，留出清晰的秩序与呼吸感。

---

### 核心系统与开源作品 · Selected Craft

| 项目 | 定位 | 核心亮点 | 入口 |
| :--- | :--- | :--- | :--- |
| **Authgebra `v0.2.0`** | 可验证关系代数授权基础设施（核心 IP） | Rust 1.98 `forbid(unsafe_code)`，统一 RBAC / ABAC / ReBAC；**14.2 ns** 零分配点查、**0.23 ms** 十万级列表过滤、Explain 因果树；21 MB 单二进制与离线 Ed25519 商业许可证 | [官网与 WASM 沙箱](https://authgebra.iluwen.cn/#sandbox) · [文档](https://docs.iluwen.cn/authgebra/quickstart) · [下载站](https://releases.iluwen.cn/) · [五语言 SDK](https://github.com/iwen-conf/authgebra-sdks) |
| **[utils-pkg](https://github.com/iwen-conf/utils-pkg)** | Go 1.24+ 安全基础库（MIT 开源 · `v0.7.0`） | 构造期 Fail-Fast 与标准 `%w` 错误链：`jwt`（`kid` 轮换与双级吊销）、`crypto`（AAD 绑定 AES-GCM + Argon2id）、`signedurl` v2、`pagination` 防篡改游标 | [源码](https://github.com/iwen-conf/utils-pkg) · [在线手册](https://docs.iluwen.cn/utils-pkg/overview) |
| **[apifox-mcp](https://github.com/iwen-conf/apifox-mcp)** | MCP 协议接口协同服务器（★32） | 连接 Apifox 接口契约与 AI 编程助手，支持自然语言创建、更新与审计 API | [源码](https://github.com/iwen-conf/apifox-mcp) |
| **[dipt](https://github.com/iwen-conf/dipt)** | 免 Docker Daemon 容器镜像拉取工具（★28） | 纯 Go 编写，无需本机安装 Docker 即可按指定 OS/Arch 拉取 OCI 镜像并打包 `.tar` 供离线部署 | [源码](https://github.com/iwen-conf/dipt) |
| **VOMS** | 志愿者组织治理全栈平台（Authgebra 标杆样板） | Go 1.26 / Hertz 五层显式架构，全量接入 Authgebra Go SDK `v0.2.0`（102 Ops）、Outbox 对账与 ADR-30 联邦登录 | [实战复盘文档](https://docs.iluwen.cn/voms/case-study) |

---

### 近期写作 · Selected Writing

- [放弃规则遍历：我们如何用 Rust 关系代数把企业权限点查压到 14.2ns](https://blog.iluwen.cn/blog/why-we-built-authgebra-with-rust-relational-algebra)
- [告别 Casbin 拼接泥潭：VOMS 志愿者平台接入 Authgebra 102 接口实战复盘](https://blog.iluwen.cn/blog/voms-casbin-to-authgebra-zero-trust-migration)
- [确定性与留白：从 14.2ns 关系代数内核到高原取景器里的慢功夫](https://blog.iluwen.cn/blog/on-determinism-and-negative-space)
- [构建系统的克制：为什么我更希望 Go 工程始终像一件小工具](https://blog.iluwen.cn/blog/go-systems-should-feel-small)
- RSS 订阅：[https://blog.iluwen.cn/feed.xml](https://blog.iluwen.cn/feed.xml) · 摄影展厅：[https://album.iluwen.cn/](https://album.iluwen.cn/)

---

<p align="center">
  <em>精简高效，毫无冗余 · Good ideas take root. Verifiable systems endure.</em>
</p>
