# n8n Automation Demos

3 个可直接导入 n8n 的生产级自动化工作流，内置**演示模式**（demoMode 开关 + pinData 预置数据）：导入后点一下执行就能看到完整效果，无需配置任何凭证。

Three production-grade n8n workflows with a built-in demo mode — run them end-to-end without any credentials.

| 工作流 | 用途 | 客户画像 |
|---|---|---|
| [youtube-distribution.json](youtube-distribution.json) | YouTube 新视频 → DeepSeek 摘要 → LinkedIn/X/Slack/Newsletter 四渠道文案分发 | 内容团队 |
| [email-to-crm.json](email-to-crm.json) | IMAP 邮件+表单 → AI 评分打标 → Sheets/Airtable/Notion CRM 三选一 → 高意向即时通知 | 销售运营 |
| [invoice-ocr.json](invoice-ocr.json) | 发票 PDF → 提取 → 结构化 → 金额勾稽校验（小计+税=总额）→ Sheets 汇总 + CSV 存档 | 财务团队 |

## 特点

- 每个 AI 节点都有降级兜底（AI 挂时不漏数据）
- 金额勾稽校验：坏数据进不了正式账
- 凭证占位符 + 详细配置说明（每个 workflow 配 README）
- 每个 workflow 附 ≤2 分钟 Loom 演示脚本（见各自 README）

## 使用

n8n → 导入 workflow JSON → 打开对应 workflow → 直接 Execute（演示模式）→ 需要真实数据时按 README 配置凭证并关闭 demoMode。

## License

MIT

## 作者

- X：[@HavenQuant](https://x.com/HavenQuant)
- 更多自动化与 AI 工具：https://github.com/blancopuffzhao-arch
