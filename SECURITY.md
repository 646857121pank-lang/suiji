# 安全与隐私说明（Security & Privacy）

**随记极简桌面待办（SuiJi）** 坚持「本地优先（Local-First）」与最小权限原则：

1. **本地数据归属**：待办、子任务、提醒与本地设置默认保存在当前用户的 `%APPDATA%\SuiJi` 目录，卸载程序不会删除您的个人记录，随时可导出为标准 Excel 或 JSON。
2. **云同步自主可控**：默认无需注册登录即可使用；即使登录账号同步会员权益，也可随时自由开关云同步，管理后台绝不读取或展示用户的待办事项正文。
3. **安装包完整性核验**：请仅通过官方网站 [https://suiji.kaituolab.cn/download/](https://suiji.kaituolab.cn/download/) 下载正式安装包，并在 Windows PowerShell 中校验 SHA-256：
   ```powershell
   Get-FileHash .\suiji-setup-v14.16.25.exe -Algorithm SHA256
   ```
4. **安全问题上报**：如发现潜在安全漏洞、异常安装包或隐私疑虑，请勿公开细节，直接发送邮件至 `postmaster@kaituolab.cn` 或通过官网 [帮助中心](https://suiji.kaituolab.cn/help/) 联系我们。
5. **正式法律文档**：
   - [隐私政策](https://suiji.kaituolab.cn/legal/privacy/)
   - [用户协议](https://suiji.kaituolab.cn/legal/terms/)