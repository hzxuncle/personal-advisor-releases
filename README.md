# 数字参谋 · 下载与更新

[查看可下载的版本](https://github.com/hzxuncle/personal-advisor-releases/releases) · Windows 和 macOS · 公开下载无需登录 GitHub

请在标有 **Latest** 的版本下展开 **Assets**，选择与你的电脑匹配的文件。如果还没有 Latest，请等待首个正式版本。GitHub 自动生成的 Source code 压缩包只含本页说明和忽略规则。

| 电脑 | 文件名末尾 | 安装方式 |
| --- | --- | --- |
| Windows 64 位，Intel 或 AMD | `windows-x64.exe` | 双击运行 |
| macOS 14 或以上，Apple 芯片 | `macos-arm64.zip` | 解压，双击「安装数字参谋」 |
| macOS 14 或以上，Intel 芯片 | `macos-x64.zip` | 解压，双击「安装数字参谋」 |

Mac 可在苹果菜单的「关于本机」查看芯片。安装包自带 Node.js、PostgreSQL 和钉钉 DWS。Windows 缺少运行库时，按微软安装窗口的提示操作。首次使用请本人完成钉钉授权并核对账号。

## 已有用户

1. 在「数据源管理 → 检查更新」查看适合本机的安装包。安装前核对版本和 SHA-256 校验值。
2. 在运行窗口按 Ctrl+C 退出，等待数据库停止，备份个人数据和配置。
3. 用原系统账号运行新安装包。请保留原有数据目录，遇到兼容性提示时停止安装并联系维护者。

每个正式版本随附三个安装包、各自的 `.sha256` 文件和一份 `latest.json`。后者用于检查更新，也可在工作台手动导入。更新检查不会自动安装软件。

请勿在公开页面提交个人资料、业务截图、数据库备份、登录信息或密钥。
