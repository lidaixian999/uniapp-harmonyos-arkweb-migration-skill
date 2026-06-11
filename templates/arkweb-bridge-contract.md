# ArkWeb Bridge Contract Template

用于定义 H5 与 HarmonyOS ArkTS 原生层之间的通信协议。

## 1. 基础协议

### Request

```ts
type BridgeRequest = {
  id: string
  action: string
  payload?: unknown
}
```

### Response

```ts
type BridgeResponse = {
  id: string
  ok: boolean
  data?: unknown
  error?: {
    code: string
    message: string
    detail?: unknown
  }
}
```

## 2. Action 列表

文件相关 action 是复杂文件出口的可选项；如果项目只需要本地 H5 资源加载，优先使用 ArkWeb rawfile 映射，不必默认增加文件 bridge。

| action | 方向 | payload | response data | 说明 |
| --- | --- | --- | --- | --- |
| app.getVersion | H5 -> Native | none | `{ version, buildTime }` | 获取应用版本 |
| network.test | H5 -> Native | `{ url, method }` | `{ status, message }` | 原生层测试网络 |
| native.scanQrCode | H5 -> Native | none | `{ result, originalValue, scanType }` | ScanKit 扫码 |
| device.scan.start | H5 -> Native | `{ filters }` | `{ sessionId }` | 开始扫描 |
| device.scan.stop | H5 -> Native | `{ sessionId }` | none | 停止扫描 |
| file.saveText | H5 -> Native | `{ fileName, content, mime }` | `{ uri }` | 可选：保存文本文件 |
| file.share | H5 -> Native | `{ uri }` | none | 可选：系统分享文件 |

## 3. 错误码

| code | message | 说明 |
| --- | --- | --- |
| PERMISSION_DENIED | 权限不足 | 用户拒绝权限 |
| NOT_SUPPORTED | 当前设备不支持 | 系统或硬件不支持 |
| TIMEOUT | 操作超时 | 网络或设备操作超时 |
| INVALID_PAYLOAD | 参数错误 | payload 缺字段 |
| NATIVE_ERROR | 原生调用失败 | 未分类错误 |

## 4. 日志要求

每次 bridge 调用至少记录：

```text
id
action
startTime
endTime
duration
ok/error
```

敏感字段如 token、手机号、身份证号、客户信息不应进入日志。

## 5. H5 调用封装建议

```ts
export async function callNative<T = unknown>(action: string, payload?: unknown): Promise<T> {
  const id = `${Date.now()}-${Math.random().toString(16).slice(2)}`
  // 这里根据项目实际 ArkWeb 注入方式实现
  return bridgeRequest({ id, action, payload })
}
```

页面不要直接调用底层 bridge，应通过业务 adapter 调用。
