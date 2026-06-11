# UniApp Vue3 to HarmonyOS ArkWeb Migration Skill

一个面向 **UniApp Vue3 小程序 / H5 项目迁移到 HarmonyOS** 的工程化迁移 Skill。

它不是一个框架，也不是一键转换器，而是一套可复用的迁移方法、排查清单和 AI 协作指令。核心目标是：在不重写全部业务的前提下，先用 **ArkWeb 承接 H5** 跑通 HarmonyOS 第一版，再逐步把高价值端能力下沉为 ArkTS 原生模块。

## 适用场景

适合：

- 已有 UniApp Vue3 小程序，需要迁移或适配 HarmonyOS。
- 页面、表单、列表、配置、数据上传等 Web 业务逻辑较多。
- 希望先快速交付 HarmonyOS 可用版本，再逐步原生化。
- 项目包含网络请求、文件导出、扫码、蓝牙、定位等端能力，需要拆分迁移。
- 团队希望用 AI/Codex 辅助梳理迁移计划和落地改造。

不适合：

- 期望把所有小程序 API 自动转换为 ArkTS API。
- 首版就必须做到完全原生体验。
- 强依赖高性能动画、重度传感器、后台长任务的应用。

## 推荐迁移路线

```text
UniApp Vue3 小程序
        |
        | 能力盘点 / 业务逻辑抽离
        v
UniApp H5 构建产物
        |
        | ArkWeb 容器承载
        v
HarmonyOS 可用版本
        |
        | Bridge + ArkTS 原生模块
        v
逐步原生化的 HarmonyOS 应用
```

核心原则：

- 先保交付，再做原生体验优化。
- 先抽离业务逻辑，再处理平台差异。
- 先跑通网络、路由、日志、配置，再迁移复杂端能力。
- 所有 `request fail`、证书、域名、端口问题都要先做分层排查。
- 蓝牙、扫码、文件、定位等能力通过 ArkWeb bridge 交给 ArkTS 原生层处理。

## 仓库结构

```text
.
├── README.md
├── SKILL.md
├── LICENSE
├── .gitignore
├── checklists/
│   ├── migration-checklist.md
│   └── network-debug-checklist.md
├── templates/
│   ├── migration-plan.md
│   └── arkweb-bridge-contract.md
└── examples/
    └── arkweb-container-notes.md
```

## 如何使用

### 人工使用

1. 阅读 `checklists/migration-checklist.md`，给项目做能力盘点。
2. 用 `templates/migration-plan.md` 输出迁移计划。
3. 如果选择 ArkWeb 路线，用 `templates/arkweb-bridge-contract.md` 设计 H5 和 ArkTS 的通信协议。
4. 遇到网络问题，按 `checklists/network-debug-checklist.md` 分层排查。

### 作为 Codex / AI Skill 使用

把本仓库中的 `SKILL.md` 放入你的 Skill 目录，或在迁移任务中直接引用它。

推荐触发语：

```text
请使用 UniApp HarmonyOS ArkWeb migration skill，帮我评估这个 UniApp Vue3 小程序如何迁移 HarmonyOS。
```

AI 执行时应该输出：

- 能力盘点表。
- 推荐迁移路线。
- ArkWeb/H5/ArkTS 分层方案。
- 网络、文件、权限、证书风险清单。
- 第一阶段可交付任务列表。
- 需要原生化的端能力清单。

## 迁移中最常见的坑

### 1. `request fail` 不等于接口代码错

它可能是：

- IP 或域名填错。
- 安全组没有放通 80/443。
- Nginx/宝塔反向代理没配置。
- HTTPS 证书不覆盖当前域名。
- App 缺少网络权限。
- 小程序合法域名未配置。
- 后端服务未启动。

判断标准：

```text
401 / 400 / 404 / 405：网络通常已经通了，继续查认证、请求体、路径、方法。
timeout：查服务器入口、安全组、Nginx、进程。
request fail：查客户端权限、证书、协议、域名策略、URL 格式。
```

### 2. `/oa`、`/app` 这类 basePath 容易被反代剥掉

如果前端应用配置了 basePath，Nginx/宝塔代理时要确认路径前缀是否保留。否则 H5 静态资源或 API 会出现 404。

### 3. 证书覆盖域名不等于覆盖子域名

`example.com` 和 `www.example.com` 的证书不一定覆盖 `api.example.com`。接口使用子域名前，必须确认 SSL 证书 SAN 包含对应域名。

### 4. 端能力不要强留在 H5

蓝牙、扫码、定位、后台任务等系统能力，建议通过 ArkWeb bridge 调 ArkTS 原生模块完成。文件保存和系统分享先验证 ArkWeb/H5 是否已经够用，只有复杂文件出口再补原生 action。

## 推荐输出物

每次迁移建议至少沉淀这些文件：

- `migration-plan.md`
- `network-debug-record.md`
- `bridge-contract.md`
- `release-checklist.md`
- `known-issues.md`

这些文档能让迁移从“试错”变成“可重复工程流程”。

## 开源说明

本仓库内容专注迁移方法论和工程模板，不绑定具体业务。

如果你基于实际项目补充案例，建议：

- 隐去服务器 IP、Token、客户名称、业务字段。
- 把真实接口替换成 `https://example.com/api/...`。
- 把真实设备能力抽象为“扫描/采集/上传/导出”等通用能力。

## License

MIT
