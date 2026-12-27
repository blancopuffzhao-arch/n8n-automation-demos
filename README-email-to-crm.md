# 邮件/表单咨询 → DeepSeek 评分打标 → CRM 自动入库

文件：`email-to-crm.json`（n8n export 格式，直接 import 即可）

## 用途

客户咨询从邮件（IMAP）或官网表单进来后，工作流**全自动**完成：

1. 归一化：邮件/表单/演示三种来源统一成一个"线索对象"
2. DeepSeek 评分（1-10）、分优先级（hot/warm/cold）、打标签、写摘要、生成回复草稿
3. 按客户用的工具路由入库：Google Sheets / Airtable / Notion 三选一（一个字段切换）
4. 高意向线索（≥8 分）自动发 Gmail 通知销售负责人；低意向只入库不打扰
5. AI 挂掉时用关键词规则降级打标，线索一条不丢

## 对准哪类客户（提案怎么讲）

| 客户画像 | 痛点 | 本 demo 对应话术 |
|---|---|---|
| 销售运营 / RevOps 团队 | 销售手工把邮件抄进 CRM、主观判优先级，平均每线索 5-10 分钟 | "线索 1 分钟内入库+评分+通知，销售只回热线索" |
| 小公司创始人（用 Sheets 当 CRM） | 没有 CRM 预算，询盘散在邮箱和表单里 | "Google Sheets 当 CRM 零成本跑起来，后面想升级 Airtable/Notion 改一个字段" |
| 营销代理（帮客户搭留资链路） | 每个客户工具不同（Notion/Airtable/HubSpot） | "同一个工作流三套 CRM 适配，交付和复刻都便宜" |

**商业价值口径**：按每天 10 条咨询、每条省 5 分钟录入+1 分钟判级算，**每天省 1 小时**；更值钱的是 hot 线索从"第二天才看到"变成"1 分钟内收到邮件"，转化窗口不再流失。

## 节点清单（27 节点，含 5 个 sticky note）

| # | 节点 | 类型 | 作用 |
|---|---|---|---|
| - | 📥 邮件触发器 | Email Trigger (IMAP) | 轮询 sales@ 收件箱（凭证没配好时静默跳过，不拖垮演示） |
| - | 📝 表单触发器 | Form Trigger | n8n 自带表单（Name/Email/Company/Message），可嵌官网 |
| - | ▶️ 演示入口 + 📦 示例咨询 | Manual Trigger + Code | 内置示例线索，点击执行零凭证跑通 |
| 🔀 | 入口汇合 | Merge (append) | 三个触发器合并（**Code 节点只认第一个输入，必须用 Merge 汇合**） |
| ⚙️ | 演示模式开关 | Code | `demoMode=true/false` 一键切换 |
| ① | 归一化 + 组装 AI 请求 | Code | 统一线索对象；**评分口径提示词在这里改** |
| ② | DeepSeek: 评分+标签+摘要+回复草稿 | HTTP Request | Header Auth 凭证；`continueErrorOutput` |
| ③ | 解析 AI → CRM 行 | Code | `crm` 字段（sheets/airtable/notion）、`ownerEmail` 在这改 |
| ②b | 降级兜底 | Code | 关键词规则打标（hot/warm 词库可自行扩展） |
| ④ | 演示模式？ | IF | true → 🎬 演示投递；false → 真实入库 |
| 🎬 | 演示投递 | Code | 打印最终 CRM 行（Loom 展示点） |
| ⑤ | 按客户 CRM 路由 | Switch | 按 `crm` 字段路由 |
| - | Google Sheets 版 CRM | Google Sheets | append，autoMapInputData 按列名映射 |
| - | Airtable 版 CRM | Airtable | create，autoMapInputData |
| - | Notion 版 CRM | HTTP Request | POST /v1/pages，Notion 凭证注入 Bearer |
| ⑥ | 高意向线索？(≥8) | IF | 评分来自 staticData，与上游节点输出形状无关 |
| - | 📧 通知销售负责人 | Gmail | 邮件正文带摘要+建议回复草稿 |
| - | 💤 低意向 | NoOp | 仅入库不打扰 |
| 🛟 | 全局错误兜底 | Error Trigger | → Slack 告警（URL 占位） |

## 如何配置凭证（生产模式）

1. **DeepSeek API Key** — `Header Auth`：name=`Authorization`，value=`Bearer sk-xxx`
2. **IMAP 邮箱** — n8n `IMAP` 凭证：Gmail 需 App Password；其他邮箱填 IMAP 服务器
3. **CRM 三选一**（在 ③ 解析节点把 `crm` 字段改成目标值）：
   - `sheets`：**Google Service Account** 凭证 + 把 SA 邮箱加进 Spreadsheet 编辑者；表格列名需与 ③ 输出字段一致（Name/Email/Company/Source/Score/Priority/Tags/Summary/ReceivedAt）
   - `airtable`：**Airtable Personal Access Token**，选 Base 和 Table，字段名同上
   - `notion`：**Notion API** Integration Token；把 integration 连到目标 database；`Tags`(multi_select)、`Priority`/`Source`(select) 的选项需在 Notion 里预建，JSON body 里的 database_id 换成真实的
4. **Gmail OAuth2** — 销售负责人邮箱（通知用）
5. **Slack Incoming Webhook** — 告警 URL 占位

然后：`⚙️` 的 `demoMode` 改 `false`；③ 节点里 `ownerEmail` 改成真实邮箱；取消 ②/Sheets/Airtable/Notion 节点的 pinData。

## 错误处理（3 层）

1. **AI 降级**：② `continueErrorOutput` → ②b 关键词打标，线索照常入库
2. **IMAP 静默跳过**：IMAP 触发器 `continueRegularOutput`，凭证/网络问题时不影响表单与演示分支
3. **全局兜底**：Error Trigger → Slack 告警

## 验证结果（本机实测，2026-12-28）

- 环境：n8n **2.50.20**，临时 SQLite（验证后已删除）
- `n8n import:workflow --input=email-to-crm.json` → **Successfully imported 1 workflow.** ✅
- REST API 以 `triggerToStartFrom=演示入口` 真实执行：**status=success，10 个节点全部执行，lastNodeExecuted=🎬 演示投递**（pinData 使演示零凭证跑通）✅
- 踩坑记录：n8n Code 节点 `$input` 只暴露第一个输入——多来源合并必须先过 Merge(append) 节点，否则 item 静默丢失（本文件已按此修复并复测通过）

## Loom 演示脚本（≤2 分钟）

| 时间 | 讲什么 | 点什么 | 展示什么 |
|---|---|---|---|
| 0:00-0:15 | "This workflow turns every inbound email or form submission into a scored, tagged CRM record — in about 30 seconds." | 全览画布 | 链路 + 三种触发器 |
| 0:15-0:35 | "Emails come from IMAP, website leads from a native n8n form, and both flow into one normalization step. DeepSeek scores intent, tags it, and drafts a reply." | 打开 ① 归一化节点 | system prompt 与评分口径 |
| 0:35-0:55 | "Run it with sample data — no keys needed." | Execute workflow | 节点逐个变绿 → 🎬 |
| 0:55-1:15 | "Here's the CRM row: score 9, hot, tagged, with a suggested reply ready to send." | 打开 🎬 输出 | 逐字段读出 CRM 行 |
| 1:15-1:40 | "You can pick the CRM per client: Google Sheets, Airtable, or Notion — it's one field. Leads scoring 8+ also email the sales owner instantly." | 指 ⑤ Switch、⑥ IF、Gmail | 三个 CRM 分支 |
| 1:40-2:00 | "If the AI is ever down, keyword rules still score and tag every lead — nothing gets lost." | 指 ②b 降级 | 降级规则代码 |

## 已知限制

- 免费版 n8n 的 IMAP 轮询间隔最小约 1 分钟；大批量邮件建议升级到 Gmail OAuth2 + webhook push（追加项）
- 每轮演示处理 1 条线索（保持 demo 清晰）；生产如需批量，把 ①③ 改成循环处理即可（约 1 小时改造）
- Airtable/Notion 的标签、下拉选项需在目标库预建，否则写入报错（README 已提醒）
