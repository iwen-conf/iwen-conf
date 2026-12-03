### Hi, I'm iwen

平时主要写 **Rust** 和 **Go**，偏后端底层和顺手的命令行小工具；闲下来喜欢背相机出去拍照。

目前在打理自己的独立工作室 [小榕树 (Banyan Studio)](https://www.iluwen.cn/)，折腾一些能直接私有化部署跑起来的基础软件。

**最近在做和维护的东西：**

- **[Authgebra](https://authgebra.iluwen.cn/)**：用 Rust 写的权限引擎。把 RBAC、ABAC 和多级组织架构放到一套关系代数里算，单次鉴权十几纳秒。做了一个浏览器里直接跑的 [WASM 在线沙箱](https://authgebra.iluwen.cn/#sandbox)，配套维护着 [五语言 SDK](https://github.com/iwen-conf/authgebra-sdks)。
- **[utils-pkg](https://github.com/iwen-conf/utils-pkg)**：自己写业务时顺手抽出来的 Go 基础库，把 JWT 密钥轮换、AES-GCM、签名 URL、游标分页这几个老要重复写的轮子放在一块。
- **[dipt](https://github.com/iwen-conf/dipt)**：不用装 Docker 就能直接从镜像仓库拉镜像存成 `.tar` 的小工具，给内网离线机器导包时省事。
- **[apifox-mcp](https://github.com/iwen-conf/apifox-mcp)**：让 Claude 这类客户端直接读写 Apifox 接口文档的 MCP 服务。

**写过的几篇笔记：**

- [放弃规则遍历：我们如何用 Rust 关系代数把企业权限点查压到 14.2ns](https://blog.iluwen.cn/blog/why-we-built-authgebra-with-rust-relational-algebra)
- [告别 Casbin 拼接泥潭：VOMS 志愿者平台接入 Authgebra 102 接口实战复盘](https://blog.iluwen.cn/blog/voms-casbin-to-authgebra-zero-trust-migration)
- [懒猫微服失联复盘：存储池未解绑引发的虚惊与数据无损恢复](https://blog.iluwen.cn/blog/lazycat-recovery-after-improper-disk-eject)
- [Windows 顽固流氓软件清理实录：从用户态深入内核边界的对抗](https://blog.iluwen.cn/blog/fighting-bundled-malware-from-user-mode-to-kernel-boundary)

---

博客：[blog.iluwen.cn](https://blog.iluwen.cn/)（[RSS](https://blog.iluwen.cn/feed.xml)） · 照片：[album.iluwen.cn](https://album.iluwen.cn/) · 文档：[docs.iluwen.cn](https://docs.iluwen.cn/)
