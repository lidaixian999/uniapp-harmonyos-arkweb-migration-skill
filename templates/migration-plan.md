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
| 网络请求 |  | Web adapter |  |  |
| 文件导出 |  | Web/Native fallback |  |  |
| 扫码/蓝牙/相机 |  | ArkTS bridge |  |  |
| 本地缓存 |  | Web Storage / Native Preferences |  |  |

## 4. 第一阶段任务

- [ ] 抽离业务 utils。
- [ ] 集中 API config。
- [ ] 增加 request adapter。
- [ ] 增加测试连接。
- [ ] 增加 CSV/JSON 手动导出兜底。
- [ ] 构建 H5。
- [ ] ArkWeb 加载 H5。
- [ ] 增加 Web console/error 日志。
- [ ] 建立 bridge contract。
- [ ] 真机验证网络、路由、权限。

## 5. ArkTS 原生化候选

| 能力 | 原生化原因 | Bridge action | 优先级 |
| --- | --- | --- | --- |
|  |  |  |  |

## 6. 网络与部署

| 项目 | 内容 |
| --- | --- |
| API 域名 |  |
| HTTPS 证书 |  |
| 健康检查 |  |
| 反向代理 |  |
| basePath |  |
| Token 策略 |  |

## 7. 验收标准

- [ ] 首屏无白屏。
- [ ] 路由返回正常。
- [ ] 测试连接可区分 401/400/timeout。
- [ ] 核心接口可用。
- [ ] 端能力通过 bridge 可用。
- [ ] 文件导出有兜底。
- [ ] 前后台切换无状态丢失。

## 8. 已知风险

| 风险 | 影响 | 缓解方案 |
| --- | --- | --- |
|  |  |  |
