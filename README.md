<div align="center">

# Talk4us · 会聊

**把想说的话，变成对方愿意听的话。**

[在线使用](https://talk4us.com) · 100% 免费 · [MIT 开源](LICENSE) · 支持私有化部署

中文 / English / 日本語

</div>

> 💡 **建议先直接试用在线版**：打开 [talk4us.com](https://talk4us.com) 就能用——免注册、免安装、免费。
> 自建部署是可选项，仅供希望完全私有化的朋友参考，见[下文](#自己部署一个)。

---

## 为什么做这个网站

不是每个人都能出口成章。很多时候我们心里明明有清楚的想法，话到嘴边却变了味：

- 想**拒绝**一个不合理的需求，打出来的字却生硬得像在下战书；
- 想**催促**对方推进，又怕显得咄咄逼人；
- 给老板写汇报、给客户写邮件，反复删改十几遍还是觉得“差点意思”；
- 换成英语、日语更慌——语法检查全绿，语气却总是不对。

Talk4us 就是为这些时刻做的。**它不是逐字翻译的机器，而是帮你优雅交流、流畅沟通的“高情商同事”**：你写下真实的想法，它帮你重写成专业、优雅、有分寸的表达——并告诉你为什么这样改。

而且，**每一次使用，都是一次外语写作课**。每条结果都附带简短的 Rationale（重构说明）：为什么换这个措辞、语气强在哪里、委婉在哪里。用得多了，地道表达自然就内化了——优雅沟通的同时，顺手把外语也学了。这就是我们做这个网站的初衷。

## 它能帮你做什么

**8 大场景，覆盖职场与生活中最难开口的时刻：**

| 场景 | 典型用途 |
| --- | --- |
| 自动检测（Auto） | 不确定选什么？引擎自动识别你的核心诉求 |
| 维权交涉 | 有理有据地争取应有的待遇与权益 |
| 向上管理 | 汇报、要资源、提异议，说进老板心里 |
| 催促 or 拒绝 | 温和施压不失分寸，婉拒对方不留疙瘩 |
| 弱连接增强 | cold email、破冰首联，让陌生人愿意回复 |
| 内部协作 | 跨部门协调、催排期，合作而非树敌 |
| 商业沟通 | 客户往来、商务谈判，专业得体 |
| 轻松社交 | 日常寒暄、闲聊接话，自然不尬 |

**其他能力：**

- **三语输出**：中文 / English / 日本語任选，输入可以中英日夹杂；
- **重构说明（Rationale）**：每次重写都解释“为什么这样更好”，看得多就学得快；
- **每周热词**：AI 每周自动检索真实热点，整理成双语学习卡片，详见[下文](#每周热词追热点顺便学外语)；
- **亮 / 暗双主题**：一键切换，自动记忆你的偏好；
- **移动端适配**：手机浏览器直接用，通勤路上也能改邮件；
- **游客即用**：打开就能体验，注册后解锁更多引擎与更高额度。

**所有重写遵循三个表达原则：**

1. **建设性**——告别弱势的 "I think"，用地道表达，守住底线；
2. **低压感**——拒绝命令式短句，让对方舒服地接受，促成合作；
3. **情绪价值**——坦诚、克制、有分寸，让每次交流都恰到好处。

## 每周热词：追热点，顺便学外语

热词是最鲜活的外语教材——新闻里在用、同事在聊，教科书却还没来得及教。Talk4us 每周自动把它们整理成双语卡片，放在主界面下方，刷到就是学到。

**它是怎么工作的：**

- **AI 每周自动检索**：按自然周抓取本周正在发酵的真实热点（以中国、美国为主，兼顾日韩），提炼成热词卡片，每周更新一批；
- **后台预生成，打开即见**：服务端每周一自动生成三语词库，启动时与每小时巡检还会补齐缺失的语言——长期没人访问后再打开，也不会卡在「AI 正在检索」的等待中；
- **词库够大、常看常新**：每种语言每周收录约 50 个词条，每次访问随机展示 8 张，并**优先展示你还没看过的**——同一周里天天来，看到的都不重样；
- **三语独立词库**：中文界面学「中 → EN」、英文界面看「EN → 中」、日文界面练「日 → EN」，跟随界面语言自动切换，点刷新按钮可随时换一批。

**每张热词卡片包含：**

| 卡片元素 | 说明 |
| --- | --- |
| 热词原文 | 最新流行语 / 新梗 / 热剧剧名 / 产品名（原文或通行译名） |
| 地道译文 | 对应的自然外语表达，不是死板的直译 |
| 所属领域 | 科技 / 数码 / 时事 / AI / 机器人 / 财经 / 科学 / 电影 / 电视剧 / 生活 |
| 事件背景 | 一句话说清这个词从哪个热点来 |
| 新闻出处 | `link ↗` 可点击，跳转该词条的新闻来源或搜索结果 |

**内容真实性保障：**

- **只收新词，拒绝炒冷饭**：每个词都必须与本月的真实事件直接相关，“元宇宙”这类过气旧词和编造的假词都会被硬性规则拦下；
- **新闻链接不做假**：出处链接优先取自真实新闻检索结果（Tavily），并经服务端白名单校验——AI 自己编造的 URL 会被直接丢弃；查不到可靠链接时，退而跳转到「热词 + 媒体名」的新闻搜索页（按网络环境自动选 Bing 或 Google News）。

## 使用指南

1. 打开 [talk4us.com](https://talk4us.com)（或你自己部署的地址），**无需注册**即可直接体验；
2. 在左侧输入框写下你的原始想法——口语化、碎片化、带情绪都没关系，越真实越好；
3. 选择**场景**（拿不准就选 `Auto` 自动检测），再在右侧选择**目标输出语言**；
4. 按 `Cmd/Ctrl + Enter`（或点击生成按钮）；
5. 右侧即呈现重写后的文案与 Rationale 说明，**一键复制**即可用于真实沟通。

> 💡 **小技巧**：不知道写什么时，往下翻翻“本周热词”找灵感——它跟随界面语言自动切换，点击区域右上角的刷新按钮可以换一批。

**游客与注册用户的区别（注册同样免费）：**

| | 游客模式 | 注册用户 |
| --- | --- | --- |
| AI 引擎 | Qwen3.7-Flash | 全部引擎（含 DeepSeek Flash 等） |
| 单次输入上限 | 300 字符 | 500 字符 |
| 使用频率 | 20 次 / 小时 | 50 次 / 小时 |

## 自己部署一个

> 只是想用的话，直接访问 [talk4us.com](https://talk4us.com) 即可，无需阅读本节。以下内容面向希望完全私有化部署的朋友。

整个项目非常轻量（Node.js / Express + 原生 JS，无构建步骤），一台最便宜的 VPS 即可跑起来。

**准备事项：**

- Node.js ≥ 18（建议 20 LTS）与 npm；
- 一个 [Supabase](https://supabase.com) 项目（免费版即可，用于用户注册登录）；
- 至少一个 AI 引擎的 API Key（任何 OpenAI 兼容接口均可，如 [智谱 GLM](https://open.bigmodel.cn/)、[DeepSeek](https://www.deepseek.com/)）。

### 1. 克隆并安装依赖

```bash
git clone https://github.com/wolfpan/talk4us.git
cd talk4us
npm install
```

### 2. 配置环境变量

在项目根目录创建 `.env` 文件：

```env
# 端口（默认 3001）
PORT=3001

# Supabase 鉴权配置（必需）
SUPABASE_URL=你的_Supabase_Project_URL
SUPABASE_ANON_KEY=你的_Supabase_Anon_Key

# AI 引擎密钥（按需填写，与 config.json 中 env: 引用对应）
ALI_API_KEY=你的_阿里云百炼_API_Key
OP_API_KEY=你的_OpenRouter_API_Key

# Tavily 新闻搜索（可选）：为每周热词提供真实新闻线索与文章链接
# 在 https://tavily.com 注册获取（免费层 1000 次/月）
TAVILY_API_KEY=tvly开头的_Tavily_API_Key

# Supabase 自动恢复（可选，强烈建议免费版配置）
# 免费版项目闲置 7 天会被暂停、全站鉴权失败。服务内置每日多次保活
# （对 /storage/v1/bucket 等端点发起真实数据库查询，符合官方
# "user database activity" 活跃口径；仅 ping Auth 配置端点无效）；
# 配置个人访问令牌后，项目万一被暂停也会自动 Restore，无需再到后台手动恢复。
# 令牌获取：https://supabase.com/dashboard/account/tokens （sbp_ 开头）
SUPABASE_ACCESS_TOKEN=你的_Supabase_Access_Token
```

> 可选：`SUPABASE_KEEPALIVE_CRON` 自定义保活时间表（默认 `0 3,9,15 * * *` 每天 3 次）；设 `SUPABASE_KEEPALIVE_DISABLED=1` 可关闭保活。
> 进阶：若把 `SUPABASE_ANON_KEY` 换成 Legacy API Keys 中的 anon key（`eyJ` 开头的 JWT，Dashboard → Project Settings → API Keys），保活还会对 REST API 发起真实表查询，活动信号更强；新式 `sb_publishable_` 密钥下 REST 会被拒 401，此为平台行为，不影响 Storage 保活通道。

### 3. 配置 AI 引擎

复制模板并编辑：

```bash
cp config.example.json config.json
```

```jsonc
{
  "defaultModel": "qwen",           // 游客默认引擎 & 未匹配时的回退引擎
  "hotwordsModel": "deepseek",      // 每周热词生成使用的引擎（缺省用 defaultModel）
  "models": {
    // 示例一：免费引擎，游客可直接使用
    "qwen": {
      "name": "Qwen3.7-Flash",        // 前端下拉框显示名称
      "url": "https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions",
      "model": "qwen3.7-flash",
      "key": "env:ALI_API_KEY",     // 支持 "env:变量名" 引用 .env，或直接写明文密钥
      "requiresLogin": false,       // 游客即可选用
      "enabled": true               // false 时不下发到前端
    },
    // 示例二：注册后才解锁的高级引擎
    "deepseek": {
      "name": "DeepSeek Flash",
      "url": "https://openrouter.ai/api/v1/chat/completions",
      "model": "deepseek/deepseek-v4.1-flash-1017",
      "key": "env:OP_API_KEY",
      "requiresLogin": true,        // 登录用户专用
      "enabled": true
    }
  }
}
```

> `config.json` 含密钥，已在 `.gitignore` 中排除；修改后**自动热加载**，无需重启服务。

**热词相关的进阶配置（均可选）：**

- `hotwordsModel`：指定热词生成使用的引擎，缺省用 `defaultModel`；该引擎缺密钥时会自动回退，热词服务不中断；
- `hotwordsSearch`：接入 [Tavily](https://tavily.com/) 真实新闻检索（免费层每月 1000 次），让每张热词卡片带上经过白名单校验的真实新闻链接：`{ "enabled": true, "key": "env:TAVILY_API_KEY", "days": 14, "queriesPerLang": 5 }`；
- `hotwordsExtras`：按语言人工补充热词（比如 AI 训练数据还没覆盖的最新热剧），直接并入当周词库，热加载即时生效。

**热词预加载（环境变量，均可选）：**

热词按自然周生成，若等用户第一个请求才触发，就要现场跑新闻检索 + AI 生成，长期没人访问后再打开会明显变慢。服务端因此改为后台定时预生成，用户始终命中原生缓存：

- 启动后 20 秒预热一次、每周一 00:10 生成新一周词库、每小时整点巡检补齐缺失语言（缓存齐全时不消耗任何 AI 额度）；预加载与用户请求共用同一份生成任务，不会重复扣额度；
- `HOTWORDS_PRELOAD_CRON`：自定义跨周预生成时间表（node-cron 五段式，服务器本地时区），默认 `10 0 * * 1`；
- `HOTWORDS_PRELOAD_DISABLED=1`：关闭全部预加载，回到「首个用户请求触发生成」的行为。

#### 免费引擎推荐

`config.json` 接受任何 OpenAI 兼容接口，以下几家目前提供可白嫖的免费额度，按同样格式填入即可：

| 引擎 | 免费情况 | 特点 |
| --- | --- | --- |
| [阿里云 Qwen3.7-Flash](https://www.aliyun.com/product/bailian) | 免费额度 | 国内直连、延迟低，**本项目默认引擎**，自建首选 |
| [硅基流动 SiliconFlow](https://siliconflow.cn/) | 注册送额度，多款开源模型免费（Qwen、DeepSeek 蒸馏版等） | 国内直连，接口为 `https://api.siliconflow.cn/v1/chat/completions` |
| [Google Gemini](https://aistudio.google.com/) (AI Studio) | 免费档每日额度 | 效果好、上下文长，但国内访问需自备网络 |
| [Groq](https://groq.com/) | 免费档 | 推理速度极快，适合在意响应时间的场景 |
| [OpenRouter](https://openrouter.ai/) | 带 `:free` 后缀的模型免费 | 一个 Key 聚合多家免费模型，每日有次数上限 |

> ⚠️ **注意响应速度**：免费档普遍有速率限制（每分钟 / 每日请求数），超限或高峰期时响应会明显变慢、甚至排队等待。个人使用足够；若要对外提供服务，建议升级付费档，或在 `config.json` 里配置多个引擎互为备份。各家免费政策变动较快，以官方页面为准。

### 4. 启动

```bash
# 开发环境
npm start

# 生产环境建议使用 PM2 守护进程
pm2 start server.js --name "talk4us"
```

服务默认运行在 `http://localhost:3001`。如需公网访问，建议用 Nginx 反向代理并配置 HTTPS 证书。

## 技术栈

Node.js / Express + 原生 JavaScript（无构建工具）· Supabase（注册登录与 JWT 鉴权）· express-rate-limit（游客 / 用户分级限流）· 热词按自然周生成并缓存（服务重启不重复消耗 AI 额度）。AI 引擎通过 `config.json` 接入任意 OpenAI 兼容接口，GLM、DeepSeek、Qwen 等即插即用。

## 开源协议

本项目基于 [MIT License](LICENSE) 开源——你可以自由使用、修改和分发，包括商业用途。如果它帮到了你，欢迎 Star 支持；也欢迎通过 Issue 和 PR 一起把它做得更好。

---

**[Talk4us.com](https://talk4us.com) — 我们不做翻译，只是帮助你更专业、优雅地表达想法。**
