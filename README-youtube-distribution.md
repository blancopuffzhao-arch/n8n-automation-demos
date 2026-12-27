# YouTube 长视频 → DeepSeek 摘要 → 多渠道分发

文件：`youtube-distribution.json`（n8n export 格式，直接 import 即可）

## 用途

YouTube 频道发布新视频后，工作流**全自动**完成：

1. 每小时检查频道新视频（去重，不重复处理）
2. 拉取视频详情（时长、播放量、描述）
3. 调用 DeepSeek（HTTP Request 直连 OpenAI 兼容接口）生成：中文/英文摘要、3 条钩子、X/Twitter 文案、LinkedIn 专业贴、邮件通讯摘要、标签
4. 按渠道路由，分发到 LinkedIn / X (Twitter) / Slack（Newsletter 为预留位）
5. AI 挂掉时自动降级为"标题+描述"基础文案，保证不漏发

## 对准哪类客户（提案怎么讲）

| 客户画像 | 痛点 | 本 demo 对应话术 |
|---|---|---|
| 内容团队 / YouTube 创作者（1-5 人） | 每个视频要花 5-6 小时手动改写 LinkedIn/Twitter/newsletter，经常漏发 | "视频发布后 1 小时内各渠道自动出文案，人只做审核" |
| 营销代理 / repurposing 服务商 | 客户多、渠道多，人工改写成本吃掉利润 | "同样的人力接 3 倍客户量；演示里给你看多平台输出质量" |
| B2B SaaS 市场团队 | 需要把长视频沉淀为可搜索的 newsletter 资产 | "摘要+标签自动归档，内部知识库同步" |

**商业价值口径**：按每周 3 个视频、每个省 2 小时人工改写算，**每周省 6 小时 ≈ 月省 24+ 小时**；漏发造成的渠道沉默成本另计。

## 节点清单（27 节点，含 5 个 sticky note）

| # | 节点 | 类型 | 作用 |
|---|---|---|---|
| - | ▶️ 演示入口 | Manual Trigger | 点击执行，用预置示例数据跑通（无需凭证） |
| - | ⏰ 生产触发器 | Schedule Trigger | 每 60 分钟检查一次（可在节点里改频率） |
| - | ⚙️ 演示模式开关 | Code | `demoMode=true/false`，一行切换演示/生产 |
| ① | YouTube API: 获取频道最新视频 | HTTP Request | `search` 接口，query auth 注入 API key |
| ② | 提取新视频 & 去重 | Code | 用 workflow static data 记住已处理视频 ID |
| ③ | 有新视频吗？ | IF | 空分支直接结束本轮 |
| ④ | 获取视频详情 | HTTP Request | 时长/播放量等，作为 AI 摘要素材 |
| ⑤ | 组装 DeepSeek 请求 | Code | **系统提示词在这里改**（输出严格 JSON） |
| ⑥ | DeepSeek: 生成摘要+各平台文案 | HTTP Request | POST chat/completions，Header Auth 凭证 |
| ⑦ | 解析 AI JSON | Code | 拆成 linkedin / x / slack / newsletter 四条 item |
| ⑦b | 降级兜底 | Code | AI 失败时用标题+描述生成基础文案 |
| 🔀 | 汇合 | Merge (append) | 两条路径合并 |
| ⑧ | 演示模式？ | IF | true → 演示投递；false → 真实渠道 |
| 🎬 | 演示投递 | Code | 打印各渠道最终文案（Loom 演示的展示点） |
| ⑨ | 按渠道路由 | Switch | 按 channel 字段路由 4 个输出 |
| - | LinkedIn / X / Slack 发布 | HTTP Request ×3 | 占位凭证；Slack 用 Incoming Webhook URL |
| 🛟 | 全局错误兜底 | Error Trigger | 捕获未处理错误 → Slack 告警 |

## 如何配置凭证（生产模式）

在 n8n 里创建 4 个 Credential（演示模式一个都不需要）：

1. **DeepSeek API Key** — 类型 `Header Auth`：name=`Authorization`，value=`Bearer sk-你的key`（platform.deepseek.com）
2. **YouTube Data API v3 Key** — 类型 `Query Auth`：name=`key`，value=Google Cloud Console 的 API key（记得在 API 库启用 YouTube Data API v3）
3. **LinkedIn Access Token** — 类型 `Header Auth`（企业号需 `urn:li:organization:xxx` 与相应权限；个人号可改接 Buffer/第三方）
4. **X API v2 Bearer Token** — 类型 `Header Auth`（x.com 开发者平台）
5. **Slack Incoming Webhook** — 不用凭证，把节点 URL 换成 `hooks.slack.com/services/...`

然后：`⚙️ 演示模式开关` 的 `demoMode` 改 `false`；① 节点 URL 里的 `YOUR_CHANNEL_ID` 换成真实频道 ID；取消 3 个 pinData（①④⑥ 节点右上角 Unpin）。

**免 API key 备选**：不想开 YouTube API 的话，① 节点 URL 可替换成 RSS 地址 `https://www.youtube.com/feeds/videos.xml?channel_id=频道ID`（返回 XML），② 节点加一层 XML→JSON 解析即可——需要的话我 30 分钟内改完交付。

## 错误处理（3 层）

1. **AI 降级**：⑥ 节点 `onError=continueErrorOutput` → AI 挂/超时/欠费时走 ⑦b，用标题+描述发基础文案，分发不中断
2. **空跑保护**：③ IF 无新视频直接结束
3. **全局兜底**：Error Trigger → Slack 告警（URL 占位）

## 验证结果（本机实测，2026-12-28）

- 环境：n8n **2.50.20**（全局安装），临时 SQLite（`N8N_USER_FOLDER=/tmp/n8n-verify`，验证后已删除）
- `n8n import:workflow --input=youtube-distribution.json` → **Successfully imported 1 workflow.** ✅
- 起服务后通过 REST API 以 `triggerToStartFrom=演示入口` 真实执行：**status=success，13 个节点全部执行，lastNodeExecuted=🎬 演示投递**（pinData 使演示路径零凭证跑通）✅
- 坑：n8n 2.50 的 task broker 默认端口也是 5679，起服务需 `N8N_RUNNERS_BROKER_PORT` 分开，否则进程直接退出

## Loom 演示脚本（≤2 分钟）

| 时间 | 讲什么 | 点什么 | 展示什么 |
|---|---|---|---|
| 0:00-0:15 | "Hi, this is a demo of an n8n workflow that turns every new YouTube video into platform-ready posts automatically." | 打开 workflow 画布，缩放全览 | 整条链路 + sticky note 概览 |
| 0:15-0:35 | "Here's the pipeline: every hour we check the channel for new uploads, DeepSeek generates the copy, and we route it to LinkedIn, X and Slack." | 点开 ⑤ 组装节点 | 展示 system prompt 与要求的 JSON 字段 |
| 0:35-0:55 | "Watch it run end-to-end — I pre-loaded sample data so it works without any API keys." | 点 Execute workflow | 节点逐个变绿，停在 🎬 节点 |
| 0:55-1:15 | "Four outputs: LinkedIn post, X thread, Slack digest, newsletter." | 打开 🎬 节点输出/执行日志 | 逐条读出 4 个渠道文案 |
| 1:15-1:40 | "Production hardening: dedup so videos never process twice; if the AI is down, a fallback copy still ships; any unexpected error pings Slack." | 指向 ② 去重、⑦b 降级、🛟 Error Trigger | 三个节点的 sticky 注释 |
| 1:40-2:00 | "This takes about a day to adapt to your channels and brand voice. Happy to do the same for your stack." | 结束 | - |

## 已知限制（对客户也这么说，显专业）

- LinkedIn 官方 API 只支持公司主页发帖（Organization URN）；个人号要走 Buffer/Ayrshare 中转
- 字幕转录未包含（demo 用标题+描述做摘要素材）；接 Whisper/YouTube transcript 是追加项
- 免费版 n8n 单实例即可跑通本流程；社区版多用户协作/审计日志是付费功能
