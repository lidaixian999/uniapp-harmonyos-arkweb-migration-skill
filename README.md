# UniApp Vue3 to HarmonyOS ArkWeb Migration Skill

一个面向 **UniApp Vue3 小程序 / H5 项目迁移到 HarmonyOS** 的工程化迁移 Skill。

它不是一个框架，也不是一键转换器，而是一套可复用的迁移方法、能力盘点模板和 AI 协作指令。核心目标是：在不重写全部业务的前提下，先用 **ArkWeb 承接 H5** 跑通 HarmonyOS 第一版，再逐步把高价值端能力下沉为 ArkTS 原生模块。

## 仓库地址

- GitHub：<https://github.com/lidaixian999/uniapp-harmonyos-arkweb-migration-skill>
- GitCode：<https://gitcode.com/2301_79741112/H5-migration-harmonyos-skill>

## 适用场景

适合：

- 已有 UniApp Vue3 小程序，需要迁移或适配 HarmonyOS。
- 页面、表单、列表、配置、数据处理等 Web 业务逻辑较多。
- 希望先快速交付 HarmonyOS 可用版本，再逐步原生化。
- 项目包含文件导出、扫码、蓝牙、星闪、定位等端能力，需要拆分迁移。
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
- 先跑通 H5 构建、ArkWeb 加载、资源路径和 bridge，再迁移复杂端能力。
- 蓝牙、星闪、扫码、定位等能力通过 ArkWeb bridge 交给 ArkTS 原生层处理。
- 文件保存/分享先确认 ArkWeb/H5 能力边界，复杂文件出口再原生化。

## 仓库结构

```text
.
├── README.md
├── SKILL.md
├── LICENSE
├── .gitignore
├── checklists/
│   └── migration-checklist.md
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
- ArkWeb 资源加载、bridge、权限和端能力风险清单。
- 第一阶段可交付任务列表。
- 需要原生化的端能力清单。

## 迁移中最常见的坑

### 1. ArkWeb 不是“小程序 API 兼容层”

不要把 `wx.*` / `uni.*` 逐个照搬成 ArkTS 调用。先做能力盘点，再抽象 Web adapter 和 native adapter。

### 2. 本地 H5 资源加载要用稳定边界

首版建议使用稳定虚拟域名加载 H5，再通过 ArkWeb 拦截请求映射到 rawfile，避免静态资源路径、字体、图片和路由刷新互相牵扯。

### 3. Bridge action 要小而稳定

Bridge 只负责请求、响应、事件和错误，不应该承载业务对象。BLE、星闪、扫码等能力用命名空间拆分。

### 4. 端能力不要强留在 H5

蓝牙、扫码、定位、后台任务等系统能力，建议通过 ArkWeb bridge 调 ArkTS 原生模块完成。文件保存和系统分享先验证 ArkWeb/H5 是否已经够用，只有复杂文件出口再补原生 action。

## 推荐输出物

每次迁移建议至少沉淀这些文件：

- `migration-plan.md`
- `bridge-contract.md`
- `release-checklist.md`
- `known-issues.md`

这些文档能让迁移从“试错”变成“可重复工程流程”。

## 开源说明

本仓库内容专注迁移方法论和工程模板，不绑定具体业务。

如果你基于实际项目补充案例，建议：

- 隐去服务器 IP、Token、客户名称、业务字段。
- 把真实设备能力抽象为“扫描/采集/上传/导出”等通用能力。

## License

MIT
