# 测试样例数据（SAMPLE-DATA.md）

> 三个工作流的 pinData 已内置这些样例，点击「▶️ 演示入口」执行即可复现。以下是每份样例的完整内容，用于：Loom 演示讲解、写 README、给客户发"预期输出"对照表。

---

## 1. youtube-distribution.json

### 样例视频（内置 pinData，两条）

- `SAMPLE_VIDEO_1`：**"How We Cut Content Repurposing from 6 Hours to 20 Minutes with n8n"**
  描述：In this video we walk through our automated content pipeline: YouTube long-form videos are summarized by DeepSeek and republished to LinkedIn, X and Slack without manual copywriting.
  时长 PT14M32S · 播放 24,500 · 赞 1,320
- `SAMPLE_VIDEO_2`：**"n8n + DeepSeek: Build an AI Summarizer in 15 Minutes"**（用于演示去重逻辑）

### 真实可用测试链接（演示时可直接给客户看）

- 任何公开长视频频道均可；常用公开示例：
  - MKBHD: `https://www.youtube.com/watch?v=HcOc7P5BMi4`
  - Fireship: `https://www.youtube.com/watch?v=5p248yoa3oE`
  - 自选任意视频链接即可（说明：workflow 只吃 YouTube API 返回的标题/描述，不依赖具体频道）

### 预期 AI 输出（DeepSeek 按 ⑤ 节点提示词返回的 JSON）

```json
{
  "summary_cn": "本期演示：用 n8n 把 6 小时的跨平台内容改写压缩到 20 分钟，覆盖工作流设计、提示词与错误处理。",
  "summary_en": "How we cut cross-platform content repurposing from 6 hours to 20 minutes using n8n and DeepSeek — workflow design, prompting and error handling.",
  "hooks": ["6小时工作缩到20分钟", "n8n 自动改写全流程", "AI 摘要+多渠道一键分发"],
  "tweet": "We replaced 6 hours of manual repurposing with a 20-min n8n workflow 🚀\n\nYouTube video → DeepSeek summary → LinkedIn + X + Slack\n\nFull walkthrough in the video.\n\n#n8n #automation #AIOps",
  "linkedin": "Most content teams spend 5-6 hours repurposing one long video across channels...",
  "newsletter": "本周更新：内容改写流水线上线。新视频发布后一小时内自动生成摘要与各平台文案，团队只需审核发布。",
  "tags": ["n8n", "automation", "DeepSeek", "content-marketing", "AI-workflow", "productivity"]
}
```

---

## 2. email-to-crm.json

### 样例表单提交（内置 pinData，lead-1）

| 字段 | 值 |
|---|---|
| Name | John Tan |
| Email | john.tan@northwind.com |
| Company | Northwind Trading Co. |
| Message | Hi, we need help automating our quote-to-CRM process with n8n. Budget is approved and we need it live in about 2 weeks. Can you share pricing and a timeline? |

### 样例邮件（发给 sales@，演示 IMAP 路径时用）

```text
From: Priya <priya@brightlabs.io>
Subject: Automation enquiry — lead routing for our sales team

Hi,

We're evaluating n8n to route website leads into Notion and alert our
sales reps on high-intent enquiries. Is this something you can set up?
We'd like to see pricing and timeline. Could also use a quick call ASAP.

Thanks,
Priya
```

### 预期 AI 输出（② 节点返回 JSON）

```json
{ "score": 9, "priority": "hot",
  "tags": ["n8n", "automation", "b2b", "50+ employees", "pricing-sensitive"],
  "summary": "B2B 客户想用 n8n 自动化报价单生成与 CRM 入库，预算已批、要求两周内上线。",
  "suggestedReply": "Hi John, thanks for reaching out! We can deliver the quote-to-CRM workflow in about 3 days. Would Tuesday 10am work for a quick scoping call?",
  "language": "en" }
```

### 降级路径触发方法（演示②b）

取消 ② 节点 pinData、把 DeepSeek 凭证留空 → 执行后走 ②b：关键词 `budget`+`ASAP` 命中 hot 词库 → score 8 / hot / tags 含 `hot-keyword`。

---

## 3. invoice-ocr.json

### 样例发票文本（内置 pinData，invoice-1；电子发票文本层）

```text
ACME SUPPLIES PTE LTD
1 Raffles Place, Singapore 048616
GST Reg No: 20-1234567-Z
----------------------------------------
TAX INVOICE
Invoice No: INV-2026-00421
Invoice Date: 2026-12-18
Due Date: 2027-01-17
----------------------------------------
Bill To:
Northwind Trading Co.
12 Marina Boulevard, Singapore 018982
----------------------------------------
Item            Qty    Unit Price   Amount
Consulting - n8n setup      2     750.00     1,500.00
DeepSeek API integration    1     1,200.00   1,200.00
Training session (4h)       1     600.00     600.00
----------------------------------------
Subtotal:                    3,300.00
GST (9%):                    297.00
TOTAL:                       3,597.00
----------------------------------------
Payment: Bank transfer within 30 days
```

### 预期结构化输出（⑤ 节点返回 JSON）

```json
{
  "invoice_number": "INV-2026-00421",
  "invoice_date": "2026-12-18",
  "due_date": "2027-01-17",
  "vendor_name": "ACME Supplies Pte Ltd",
  "vendor_tax_id": "20-1234567-Z",
  "buyer_name": "Northwind Trading Co.",
  "currency": "SGD",
  "line_items": [
    {"description": "Consulting - n8n setup", "quantity": 2, "unit_price": 750, "amount": 1500},
    {"description": "DeepSeek API integration", "quantity": 1, "unit_price": 1200, "amount": 1200},
    {"description": "Training session (4h)", "quantity": 1, "unit_price": 600, "amount": 600}
  ],
  "subtotal": 3300, "tax_rate": 9, "tax_amount": 297, "total_amount": 3597,
  "notes": "Payment: Bank transfer within 30 days"
}
```

校验：3300 + 297 = 3597 ✓ → `status=booked`，不触发人工复核。

### 第二份样例（金额对不上，演示 needs_review 分支）

把上面 TOTAL 改成 `3,600.00`（或 Subtotal 改 3,303.00）→ ⑥ 校验 diff=3.00 → `needs_review=true` → ⑧ IF 走 false → Slack 复核提醒，Sheet 里 status=needs_review。

### 生产 webhook 测试（真实上传）

```bash
# 工作流激活后，本地向 webhook 发 PDF（binary 字段名 data）
curl -X POST "http://<n8n实例>/webhook/invoice-inbox" \
  -F "data=@/path/to/invoice.pdf" -H "Content-Type: multipart/form-data"
# 返回示例：
# {"ok":true,"invoiceNumber":"INV-2026-00421","vendorName":"ACME Supplies Pte Ltd","totalAmount":3597,"currency":"SGD","status":"booked","needsReview":false}
```

---

## 通用演示技巧

1. **零凭证演示**：三个工作流的演示路径全部依赖 pinData，客户看 Loom 或自己导入后点击执行都能跑通——这是作品集最大的卖点（"不需要你提供任何密钥就能看到效果"）。
2. **展示降级**：演示"AI 挂了怎么办"时，取消 DeepSeek 节点的 pin + 清空凭证再执行，即可看到降级链路（提案里可把这段 15 秒加进 Loom 结尾）。
3. **数据脱敏**：以上样例全部为虚构公司/邮箱/发票号，客户演示与提案附件可直接使用，无需再处理。
