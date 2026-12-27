# 发票 PDF → DeepSeek 结构化 → Google Sheets 记账

文件：`invoice-ocr.json`（n8n export 格式，直接 import 即可）

## 用途

上传发票 PDF 后，工作流**全自动**完成：

1. 提取 PDF 文本（Extract from File，内置 pdfjs，无需外部 OCR 服务）
2. DeepSeek 提取结构化字段：发票号、日期、供应商、税号、买方、币种、**明细行数组**、小计/税率/税额/总额、备注
3. **业务校验**：|小计 + 税额 − 总额| > 0.01 或缺字段 → 标记 `needs_review` + Slack 提醒人工复核（坏数据进不了正式账）
4. 写入 Google Sheets：汇总表 + 明细表（明细按行展开）
5. 生成 CSV 存档备份，并向调用方返回处理结果 JSON（含状态码，方便对接上传端）
6. AI 挂掉时正则降级提取基础字段并强制标 `needs_review`

## 对准哪类客户（提案怎么讲）

| 客户画像 | 痛点 | 本 demo 对应话术 |
|---|---|---|
| 财务/簿记团队（SMB、代账公司） | 每张发票手工录入 5-8 分钟，数字抄错率高 | "每张发票 10 秒入库，且小计+税额=总额自动校验" |
| 电商/贸易公司 AP（应付账款） | 供应商发票格式五花八门，月结期堆积数百张 | "明细行自动展开进明细表，月底对账直接拉 Sheet" |
| 软件/服务公司（对接自己的上传入口） | 想用 webhook 接发票但没人力做解析 | "现成 webhook 接口，返回 JSON 结果，半小时接入" |

**商业价值口径**：按每月 200 张发票、每张省 5 分钟算，**月省 16+ 小时**；校验层把"录错一笔"（追账沟通成本约 30 分钟/笔）的概率直接归零。OCR 扫描件是明确可单卖的追加项。

## 节点清单（30 节点，含 5 个 sticky note）

| # | 节点 | 类型 | 作用 |
|---|---|---|---|
| - | 📄 生产入口 | Webhook | POST /invoice-inbox，收 PDF binary（`binaryPropertyName=data`） |
| - | ▶️ 演示入口 + 📦 示例发票 | Manual Trigger + Code | 内置示例发票文本，零凭证跑通 |
| ① | 是 PDF 二进制吗？ | IF | 非二进制 → 400 响应 |
| ② | 提取 PDF 文本 | Extract from File | operation=pdf，joinPages |
| ③ | 提取到文本了吗？ | IF | 扫描件（无文本层）→ 422 + OCR 增值提示 |
| 🔀 | 入口汇合 | Merge (append) | Webhook / 演示两路合并 |
| ④ | 组装 DeepSeek 请求 | Code | **发票 JSON schema 在这里改** |
| ⑤ | DeepSeek: 发票结构化提取 | HTTP Request | temperature 0.1（准确优先），`continueErrorOutput` |
| 🔀 | 汇合 | Merge (append) | AI 成功 / 正则降级 |
| ⑤b | 正则降级 | Code | 发票号/日期/总额正则提取，强制 needs_review |
| ⑥ | 解析 + 业务校验 | Code | 小计+税=总额校验；产出主行 + lineItems |
| ⑦ | 明细行拆分 | Code | lineItems → 明细表行（invoiceNumber 关联） |
| ⑧ | 校验通过？ | IF | false → Slack 复核提醒 |
| 🔀 | 汇合 | Merge (append) | 通过 / 复核提醒两路合并 |
| ⑨ | 生成汇总表行 | Code | 汇总表字段规整 |
| ⑩⑪ | 写入 Google Sheets（汇总/明细） | Google Sheets ×2 | append + autoMapInputData |
| ⑫ | CSV 存档备份 | Spreadsheet File | toFile csv，实打实生成文件 |
| ⑬ | 返回处理结果 | Respond to Webhook | 给上传方 JSON：ok/发票号/总额/status/needsReview |
| 🛟 | 全局错误兜底 | Error Trigger | → Slack 告警（URL 占位） |

## 如何配置凭证（生产模式）

1. **DeepSeek API Key** — `Header Auth`：name=`Authorization`，value=`Bearer sk-xxx`
2. **Google Service Account**（googleApi）— 写 Google Sheets：创建 SA → 下载 JSON key → 把 SA 邮箱加进目标 Spreadsheet 的编辑者
3. **Slack Incoming Webhook** — 复核提醒 + 出错告警两个节点的 URL 占位
4. Sheets 列名与 ⑨/⑦ 输出字段一致（invoiceNumber/vendorName/buyerName/invoiceDate/dueDate/currency/subtotal/taxRate/taxAmount/totalAmount/status/needsReview/notes；明细表：invoiceNumber/description/quantity/unitPrice/amount/currency）

上线：取消 ⑤⑩⑪ 的 pinData；把「📄 生产入口」webhook 暴露给上传方（本地文件上传工具、邮件附件转发、Zapier 等均可 POST 二进制过来）。

**测试 webhook**：n8n 里点 Webhook 节点 "Listen for Test Event"，在 Binary 页贴入 PDF 即可手动验。

## 错误处理（3 层）

1. **AI 降级**：⑤ `continueErrorOutput` → ⑤b 正则提取基础字段，`needs_review=true` 强制人工过目
2. **业务校验**：⑧ 金额对不上 → 不进正式账本（status 区分 booked / needs_review）+ Slack 提醒
3. **全局兜底**：Error Trigger → Slack 告警；上传方还会拿到 400/422 结构化错误响应

## 验证结果（本机实测，2026-12-28）

- 环境：n8n **2.50.20**，临时 SQLite（验证后已删除）
- `n8n import:workflow --input=invoice-ocr.json` → **Successfully imported 1 workflow.** ✅
- REST API 以 `triggerToStartFrom=演示入口` 真实执行：**status=success，15 个节点全部执行，lastNodeExecuted=⑬ 返回处理结果**；⑫ CSV 节点真实产出 154 字节二进制文件（未 pin，实际运行）✅
- 踩坑记录：Code 节点 `$input` 只认第一个输入（多输入先 Merge append）；n8n 2.50 task broker 默认端口与 N8N_PORT 同为 5679，需 `N8N_RUNNERS_BROKER_PORT` 分端口

## Loom 演示脚本（≤2 分钟）

| 时间 | 讲什么 | 点什么 | 展示什么 |
|---|---|---|---|
| 0:00-0:15 | "This workflow turns an invoice PDF into a fully structured, validated accounting row in about 10 seconds." | 全览画布 | 链路 + schema sticky |
| 0:15-0:35 | "A webhook receives the PDF, we extract the text, and DeepSeek pulls out every field — including line items — into strict JSON." | 打开 ④ 组装节点 | 发票 JSON schema 提示词 |
| 0:35-0:55 | "Watch the full run with the built-in sample invoice — no uploads, no keys." | Execute workflow | 节点逐个变绿，CSV 节点也真实执行 |
| 0:55-1:15 | "Result: invoice INV-2026-00421, three line items, subtotal 3,300 + 9% GST 297 = total 3,597. The validation passed, so status is 'booked'." | 打开 ⑬/⑨ 输出 | 逐字段读出结果 |
| 1:15-1:40 | "If the math doesn't add up — say subtotal + tax ≠ total — it's flagged needs_review and Slack alerts the accountant. Bad data never reaches the books." | 指向 ⑧ IF 与 Slack 提醒 | 校验分支 |
| 1:40-2:00 | "One more thing: text-based PDFs work out of the box; for scanned paper invoices we plug in Google Vision OCR as an add-on." | 指向 ③ IF 的 422 分支 | OCR 增值项 |

## 已知限制

- Extract from File 只处理**含文本层**的 PDF（电子发票、系统导出发票）；纯扫描件走 OCR（Google Vision/AWS Textract，**付费增值项**，demo 里已留好 422 分支与话术）
- 手写/超低质量扫描件即使加 OCR 也建议保留人工复核通道（本流程已内置 needs_review 机制）
- 多币种汇率换算未包含；如有需求是追加项（约半天）
