# Migration Plan Template

## 1. 项目概览

| 项目 | 内容 |
| --- | --- |
| 当前平台 |  |
| 当前技术栈 |  |
| 目标平台 | HarmonyOS |
| 首版迁移路线 | ArkWeb / ArkUI 原生 / 混合 |
| 预计周期 |  |
| 首版目标 |  |

## 2. 迁移策略

推荐路线：

```text
UniApp Vue3 -> H5 build -> ArkWeb container -> ArkTS native bridge
```

选择原因：

- 
- 
- 

## 3. 能力分类

| 功能 | 当前实现 | 迁移方式 | 风险 | 负责人 |
| --- | --- | --- | --- | --- |
| 页面 UI |  | H5 复用 |  |  |
| 本地 H5 资源 |  | ArkWeb rawfile / remote H5 |  |  |
| 文件导出 |  | H5 优先 / 复杂出口 native fallback |  |  |
| 扫码/蓝牙/星闪/相机权限 |  | ArkTS bridge |  |  |
| 本地缓存 |  | Web Storage / Native Preferences |  |  |

## 4. 第一阶段任务

- [ ] 抽离业务 utils。
- [ ] 增加 CSV/JSON 手动导出兜底。
- [ ] 构建 H5。
- [ ] ArkWeb 加载 H5。
- [ ] 配置虚拟域名和 rawfile 资源映射。
- [ ] 增加 Web console/error 日志。
- [ ] 建立 bridge contract。
- [ ] 真机验证首屏、路由、权限和 bridge。

## 5. ArkTS 原生化候选

| 能力 | 原生化原因 | Bridge action | 优先级 |
| --- | --- | --- | --- |
|  |  |  |  |

## 6. ArkWeb 容器与 Bridge

| 项目 | 内容 |
| --- | --- |
| H5 加载方式 | 本地 rawfile / 远程 H5 |
| 虚拟域名 |  |
| 路由模式 | hash / history |
| 静态资源映射 |  |
| Bridge 通道 | WebMessagePort / JS proxy / other |
| Native action 命名空间 |  |
| 事件回传模型 |  |

## 7. 验收标准

- [ ] 首屏无白屏。
- [ ] 路由返回正常。
- [ ] 本地资源、字体、图片加载正常。
- [ ] 端能力通过 bridge 可用。
- [ ] 文件导出有兜底。
- [ ] 前后台切换无状态丢失。

## 8. 已知风险

| 风险 | 影响 | 缓解方案 |
| --- | --- | --- |
|  |  |  |
