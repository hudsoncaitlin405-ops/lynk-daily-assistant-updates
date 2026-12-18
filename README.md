# 领克每日任务助手 · 更新源

本仓库只用于公开分发 Android 应用的更新清单和已签名 APK，不包含任何用户的领克令牌、设备标识、推送密钥或签名私钥。

## 应用内更新地址

`https://github.com/hudsoncaitlin405-ops/lynk-daily-assistant-updates/releases/latest/download/update.json`

应用会检查 `versionCode`，下载新 APK，并校验 SHA-256 与发布证书指纹。Android 系统会要求用户手动确认安装。

## 说明

- 非官方个人工具，与领克官方无关。
- 自动签到与分享可能受活动规则及账号风控限制。
- 安装包中的通用协议参数从官方客户端提取，仅建议信任的朋友测试。