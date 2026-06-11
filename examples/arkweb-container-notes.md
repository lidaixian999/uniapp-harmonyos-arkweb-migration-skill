# ArkWeb Container Notes

这不是完整 HarmonyOS 工程代码，而是 ArkWeb 容器实现时需要关注的要点清单。

## 1. 容器职责

ArkWeb 容器建议只负责：

- 加载本地或远程 H5。
- 注入 bridge。
- 转发 console/error 日志。
- 处理权限。
- 提供原生能力代理。
- 暴露版本、环境、当前 URL 等诊断信息。

不要把大量业务逻辑写进容器。

## 2. 加载策略

### 本地 H5

适合离线可用、发布稳定的应用。

注意：

- 静态资源路径。
- hash/history 路由。
- 缓存更新。
- 包体大小。

### 远程 H5

适合频繁更新的业务。

注意：

- HTTPS。
- 白屏兜底。
- 首屏速度。
- 版本兼容。
- 离线失败页。

## 3. 诊断信息

建议在调试版本内置诊断面板：

```text
App version:
Build time:
H5 version:
Current URL:
Network status:
Last request:
Last bridge action:
```

## 4. 首版必须验证

- 冷启动加载。
- 返回键。
- 前后台切换。
- 网络断开再恢复。
- HTTPS 证书异常。
- 原生权限拒绝。
- H5 JS 报错。
- Bridge 超时。

## 5. 常见错误

| 现象 | 可能原因 |
| --- | --- |
| 白屏 | 静态资源路径错误、JS 报错、证书错误 |
| 接口 request fail | 权限、HTTPS、域名、服务未通 |
| 路由刷新 404 | history 模式 fallback 缺失 |
| bridge 无响应 | 注入时机错误、id 未匹配、原生异常 |
| 文件无法保存 | Web 容器下载能力受限，需要原生保存 |
