# 薪火数卡 · 2FA 动态验证码工具

纯前端离线计算的 TOTP（RFC 6238，谷歌身份验证器同款算法）在线验证码工具，专为新手用户优化。

- 访问域名：`https://2fa.xinhuo.cloud`
- 零后端依赖、零外部 CDN 依赖，密钥仅保存在浏览器内存中，绝不上传服务器。
- 支持自动提取密钥（16/32 位 Base32、`otpauth://` 链接、整段卡密如 `账号----密码----密钥`）。
- 支持一键复制、格式校验与时间校准（通过本站 `HEAD` 响应头校准时钟）。

## 部署方式

### 方式一：GitHub Pages（推荐，零服务器成本）

1. 在域名服务商（如 Cloudflare / 阿里云 / 腾讯云）为 `xinhuo.cloud` 添加 DNS 解析记录：
   - 类型：`CNAME`
   - 主机记录：`2fa`
   - 记录值：`yueplus123.github.io`
2. 仓库根目录已内置 `CNAME` 文件（`2fa.xinhuo.cloud`），DNS 生效后在 GitHub 仓库 `Settings -> Pages` 中勾选 **Enforce HTTPS** 即可。

### 方式二：自有服务器（Nginx / Caddy）

```bash
git clone https://github.com/yueplus123/xinhuo-2fa.git /var/www/xinhuo-2fa
```

使用 Caddy 一键自动签发 HTTPS 证书：

```caddyfile
2fa.xinhuo.cloud {
    root * /var/www/xinhuo-2fa
    file_server
}
```
