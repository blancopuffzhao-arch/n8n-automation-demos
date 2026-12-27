# Upwork 提案模板（3 条首行 + Demo 链接用法）

> 用法总纲：Upwork 首行只显示前 2-3 句，**必须一句话点中客户的痛点 + 给出方案 + 给出时间**（对应调研报告 1.1 的"你 X 问题，我计划 Y 方案，预计 Z 小时"）。第二条贴 2 分钟 Loom 链接（对应客户类型的 demo），第三条给交付物清单。**不要**在首段自我介绍，不要复制 JD 原文。

---

## 模板 A —— 内容团队 / YouTube 创作者（配 youtube-distribution.json）

**首行（直接复制，把 [X] 换成 JD 里的具体数字）：**

> Your team currently spends 5-6 hours per video rewriting it for LinkedIn/X/newsletter — I'd set up an n8n workflow that watches your channel, generates a summary + channel-native copy via DeepSeek, and posts everywhere within an hour of publishing, with a fallback so nothing ever gets missed. Estimated setup: 6-8 hours including a 2-min walkthrough video like this one: [贴 Loom 链接].

**第二段（交付物 + 背书）：**

> Deliverables: importable n8n workflow JSON, credential setup guide, brand-voice prompt you can edit yourself, and a 30-min handover call. I've already built and tested this exact pipeline on n8n 2.50 — demo run in the video (zero API keys needed to watch it work).

**何时用**：JD 提到 "repurpose / repurposing / content distribution / YouTube automation / LinkedIn posts / summary" 任何一个词；客户是创作者、agency 或 SaaS 市场团队。

---

## 模板 B —— 销售运营 / 小公司创始人（配 email-to-crm.json）

**首行：**

> Your sales team is manually copying every email and form submission into the CRM and guessing lead priority — I'd build an n8n flow that normalizes both sources, scores and tags each lead with AI (DeepSeek), writes it to Sheets/Airtable/Notion in under a minute, and emails your reps instantly when a lead scores 8+. Estimated setup: 5-7 hours; here's a 2-min demo of the finished workflow: [贴 Loom 链接].

**第二段：**

> Deliverables: one workflow with a one-field switch between Google Sheets / Airtable / Notion, AI scoring prompt you can tune, Gmail alerts for hot leads, and error fallbacks so no lead is ever lost — plus a 30-min handover. Tested end-to-end on n8n 2.50.

**何时用**：JD 提到 "lead / CRM / sales ops / Airtable / Notion / inbox automation / tagging"；客户是创始人、RevOps 或做留资链路的 agency。

---

## 模板 C —— 财务 / 簿记团队（配 invoice-ocr.json）

**首行：**

> Your team is hand-typing invoice data into spreadsheets (5-8 min each, with copy errors) — I'd build an n8n workflow that receives invoice PDFs, extracts every field with DeepSeek, validates that subtotal + tax = total, and writes both summary and line-item rows to Google Sheets with a CSV archive; flagged invoices alert Slack instead of hitting the books. Estimated setup: 6-9 hours; 2-min demo here: [贴 Loom 链接].

**第二段：**

> Deliverables: webhook-ready workflow (your upload tool just POSTs the PDF), strict JSON extraction schema, validation rules, backup CSV, and handover docs. Scanned paper invoices can be added via Google Vision OCR as a separate module. Tested end-to-end on n8n 2.50.

**何时用**：JD 提到 "invoice / OCR / bookkeeping / accounting / PDF / Google Sheets / data extraction"；客户是财务外包、电商、贸易公司或 SaaS AP 团队。

---

## 把 demo 链接贴进提案的用法说明

1. **Loom 设置**：标题用客户痛点命名，例如 `Invoice PDF → Google Sheets in 10 seconds (n8n + DeepSeek)`；关掉注释气泡自动播放；时长压到 2 分钟内。
2. **贴的位置**：Upwork 提案里 Loom 链接放**首段末尾**（不是附件，不是结尾）。Upwork 会在提案预览里解析出视频缩略图，缩略图本身就是点击率最高的元素。
3. **别发原始 JSON 文件**：提案阶段只给视频 + 截图（画布全景图一张就够）。JSON 是签约后的交付物——发早了就白嫖。
4. **价格锚定**：视频结尾口播一句 "adapting this to your channels/CRM usually takes N days"（对应上面 Z 小时），让报价有依据；头 3 单按调研结论定 $50-150 换 5 星评价。
5. **复用**：同一客户类型 3 次提案后，如果 Loom 观看数低，检查首行是否点中了 JD 的具体痛点词；改首行比重录视频便宜。

## 报价对照（调研 1.1 节口径）

| 项目 | 报价区间 | 本 demo 对应 |
|---|---|---|
| 简单单条（按条） | $20-55 | 直接卖"改渠道+换提示词"的定制版 |
| 诊断+搭建+文档打包 | $500-1000/工作流 | 3 个 demo 的完整交付形态 |
| 复杂 onboarding 自动化 | $2500 | email-to-crm 扩展到多来源+审批+对账 |
| 月度维护 retainer | $200-1000/月 | 交付后主动卖（利润率最高） |
