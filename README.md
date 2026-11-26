# Shlink for TOS 7

Shlink 提供创建短链接、跳转和访问统计的 HTTP 服务。此安装包使用上游镜像和 SQLite，面向 x86_64 和 aarch64 TNAS。

## 初始配置

1. 安装 Docker Engine 并启动 Shlink。HTTP 服务监听 NAS 的 18793 端口。
2. 在 Docker 管理器中设置容器的 `DEFAULT_DOMAIN` 为短链接使用的域名或地址，并使该地址能到达 Shlink。首次启动的预设域名 `shlink.test` 用于本地配置。使用 HTTPS 代理时，将 `IS_HTTPS_ENABLED` 改成 `true`。
3. 在容器终端执行 `shlink api-key:generate`。在兼容客户端中添加服务器地址与刚生成的 API 密钥，或将它作为请求头 `X-Api-Key` 调用 Shlink API。API 密钥仅交给授权的管理员。

## 数据与备份

SQLite 数据、API 密钥及短链接记录保存在挂载到 `/etc/shlink/data` 的 Docker 数据卷中。停止 Shlink 后备份该卷。保持同一数据卷时，容器重建会保留已创建的短链接。

[上游项目与文档](https://shlink.io/) · [API 参考](https://api-spec.shlink.io/) · [TOS 安装包](https://github.com/LuYifei-TOS-Apps/tos-shlink/releases)

[隐私政策 / Privacy policy](PRIVACY.md)
