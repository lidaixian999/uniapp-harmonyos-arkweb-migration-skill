# Network Debug Checklist

用于排查 HarmonyOS / ArkWeb / UniApp H5 迁移中的 `request fail`、超时、证书、域名、反向代理问题。

## 1. 先确认实际请求 URL

记录完整 URL：

```text
protocol:
host:
port:
path:
method:
```

常见错误：

- IP 少写一位。
- `http` / `https` 写错。
- 多了或少了 basePath，例如 `/oa`。
- 接口只支持 POST，但用 GET/HEAD 测试。

## 2. 本机公网测试

```bash
curl -i --max-time 5 https://example.com/api/health
```

或：

```bash
curl -i --max-time 5 -X POST https://example.com/api/upload \
  -H 'Content-Type: application/json' \
  -d '{}'
```

结果解释：

| 返回 | 说明 |
| --- | --- |
| 200 | 网络和接口基本正常 |
| 400 | 网络正常，请求体不符合要求 |
| 401 | 网络正常，认证/Token 问题 |
| 404 | 路径/basePath/反代问题 |
| 405 | 请求方法错误 |
| timeout | IP、端口、安全组、Nginx、进程问题 |
| TLS error | 证书、域名、链路问题 |

## 3. 服务器本机测试

登录服务器后测试服务进程：

```bash
curl -i --max-time 5 http://127.0.0.1:3000
curl -i --max-time 5 http://127.0.0.1:3100/oa
curl -i --max-time 5 http://127.0.0.1:3200/app
```

如果本机不通，优先查：

- 服务是否启动。
- 端口是否监听。
- 环境变量是否缺失。
- 数据库是否连接失败。

## 4. 云安全组 / 防火墙

确认放通：

```text
TCP 80
TCP 443
TCP 22
```

如需调试其他端口，再临时放通，发布后收敛。

## 5. Nginx / 宝塔反向代理

如果应用使用 basePath：

```text
/oa
/app
```

确认代理不要错误剥离路径。

示例：

```nginx
location /oa {
  proxy_pass http://127.0.0.1:3100;
}
```

如果写成带尾斜杠的某些形式，可能导致路径改写，需要结合实际 Nginx 配置确认。

## 6. HTTPS 证书

检查：

- 证书是否过期。
- 证书 SAN 是否包含实际请求域名。
- 是否包含完整证书链。
- 是否把证书部署到网站 SSL，而不是面板 SSL。

命令：

```bash
openssl s_client -connect example.com:443 -servername example.com
```

## 7. HarmonyOS 权限

确认应用声明网络权限：

```text
ohos.permission.INTERNET
```

如果通过 ArkWeb 加载远程页面，也要确认外层应用有网络权限。

## 8. 客户端错误提示建议

不要只显示：

```text
request fail
```

应该显示：

```text
请求地址
HTTP 状态
服务端 message
超时/证书/权限提示
```

推荐内置“测试连接”按钮，避免现场靠日志猜。
