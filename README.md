# 知乎数据 API · 知乎数据采集接口（Zhihu API）：问题、回答、文章、评论、知乎热榜

简体中文 | [English](README.en.md)

用代码或 AI 取知乎的公开数据：按关键词搜问题、回答和文章，读一篇回答或文章的全文，导出评论，取知乎热榜和任意用户的回答、文章。19 个接口，一把 [DataXAPI](https://dataxapi.com/zh/?ref=gh-zhihu-api) Key 都能调，按次付费，$0.002 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：注册送 $0.10 试用，在这里最多 50 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-zhihu-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-zhihu-api) · [一条命令接进 AI](#让-ai-直接用一条命令接好)。最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 能用来做什么

| 想做的事 | 用哪个接口 | 价格 | 教程 |
|---|---|---|---|
| 取知乎热榜 | [`zhihu.trends.list`](https://dataxapi.com/zh/apis/zhihu/trends/list/?ref=gh-zhihu-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/hot-lists-to-one-table.md) |
| 按关键词搜问题、回答和文章 | [`zhihu.posts.search`](https://dataxapi.com/zh/apis/zhihu/posts/search/?ref=gh-zhihu-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/zhihu-api-python.md) |
| 读一篇回答的全文 | [`zhihu.answers.get`](https://dataxapi.com/zh/apis/zhihu/answers/get/?ref=gh-zhihu-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/zhihu-api-python.md) |
| 知乎文章转 Markdown | [`zhihu.articles.get`](https://dataxapi.com/zh/apis/zhihu/articles/get/?ref=gh-zhihu-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/zhihu-article-to-markdown.md) |
| 导出一个回答下的评论 | [`zhihu.answers.comments.list`](https://dataxapi.com/zh/apis/zhihu/answers/comments/list/?ref=gh-zhihu-api) | $0.002 一次 |  |
| 取一个用户写过的回答 | [`zhihu.users.answers.list`](https://dataxapi.com/zh/apis/zhihu/users/answers/list/?ref=gh-zhihu-api) | $0.002 一次 |  |

## 让 AI 直接用：一条命令接好

WorkBuddy、Claude Code、Codex、Cursor 都能这样接。[先注册](https://dataxapi.com/zh/signin/?button=gh-zhihu-api)（免费试用，不用绑卡），电脑装好 Node.js 20 以上，把要接的客户端打开过一次再退出，然后在终端运行：

```bash
npx -y dataxapi@latest connect
```

核对浏览器里的验证码，点同意就接好了，不用复制 Key。它先备份原来的配置，只加 DataXAPI 这一项；想撤销，末尾加 `--undo`。重开客户端，直接说：

> 搜知乎上“第一台咖啡机怎么选”的回答，读赞最多的 5 篇，列出主要观点和分歧

查接口和价格免费，可以让它先报价再取。别的客户端看[手动配置](#接进-aimcp)。

## 不写代码：网页上先免费导出

打开网页，贴一条链接就能导出，存成 CSV。**不用注册**，免费，每天次数有限：

- [知乎回答导出](https://dataxapi.com/zh/tools/zhihu-answer-export/?ref=gh-zhihu-api)：前 20 条

边看边导，装[浏览器插件](https://dataxapi.com/zh/tools/browser-extension/?ref=gh-zhihu-api)：在网页上点一下，评论、作品和搜索结果存成 Excel，超出免费的部分按次付费。

## 快速开始

1. [注册拿 Key](https://dataxapi.com/zh/signin/?button=gh-zhihu-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
# 知乎内容搜索：$0.002 一次
curl -G "https://api.dataxapi.com/v1/zhihu/posts/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=咖啡机推荐'
```

用 Python 是这样：

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.zhihu.posts.search(query="咖啡机推荐")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 咖啡机推荐` |

## 真实返回长什么样

2026-12-25 真跑的一次知乎热榜（`zhihu.trends.list`），返回 30 条，花了 $0.002。其中几条：

| 名次 | 内容 | 热度 |
|---:|---|---:|
| 2 | 如何看待Deepseek拿着最少的卡却被抱着最大的期望？ | 4,030,000 |
| 5 | 东北方言“干啥”，是否已经在全国范围替代了“干什么”、“做什么”？ | 1,970,000 |
| 6 | 雷军称手机市场竞争难度远超汽车，厂商市场份额相差无几，为什么手机行业这么… | 1,850,000 |
| 9 | 持续低温广东人仍坚持天天洗澡，这一习惯背后有哪些现实考量？ | 1,250,000 |
| 27 | 炖鸡汤怎么做才好吃？ | 710,000 |

每条带的字段：`id`、`name`、`rank`、`heat`。

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 全部 19 个接口

| 类别 | 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|---|
| 内容 | [知乎内容搜索](https://dataxapi.com/zh/apis/zhihu/posts/search/?ref=gh-zhihu-api) | 按搜索词取一页知乎的回答和文章，可只要其中一种，可按相关、最新或最多赞同排。 | $0.002 一次 | `zhihu.posts.search` |
| 热榜和趋势 | [知乎热榜](https://dataxapi.com/zh/apis/zhihu/trends/list/?ref=gh-zhihu-api) | 取知乎热榜：上榜的问题、名次、热度（约数）、回答数、关注数、提问时间、摘要和配图；编号可直接用来取问题详情。 | $0.002 一次 | `zhihu.trends.list` |
| 回答 | [知乎回答详情](https://dataxapi.com/zh/apis/zhihu/answers/get/?ref=gh-zhihu-api) | 按回答编号或链接取一条知乎回答：所属问题、正文、作者、发布时间。 | $0.002 一次 | `zhihu.answers.get` |
| 回答 | [知乎回答评论](https://dataxapi.com/zh/apis/zhihu/answers/comments/list/?ref=gh-zhihu-api) | 按回答编号取一页知乎评论：正文、评论者、点赞数、回复数、发布时间、IP 属地。 | $0.002 一次 | `zhihu.answers.comments.list` |
| 文章 | [知乎文章详情](https://dataxapi.com/zh/apis/zhihu/articles/get/?ref=gh-zhihu-api) | 按文章编号或链接取一篇知乎专栏文章：标题、正文、作者、赞同数、评论数、话题。 | $0.002 一次 | `zhihu.articles.get` |
| 账号 | [知乎用户回答](https://dataxapi.com/zh/apis/zhihu/users/answers/list/?ref=gh-zhihu-api) | 按主页地址里的用户名取一页该知乎用户写的回答，从最新的开始。 | $0.002 一次 | `zhihu.users.answers.list` |
| 账号 | [知乎用户文章](https://dataxapi.com/zh/apis/zhihu/users/articles/list/?ref=gh-zhihu-api) | 按主页地址里的用户名取一页该知乎用户写的专栏文章，从最新的开始。 | $0.002 一次 | `zhihu.users.articles.list` |
| 账号 | [知乎用户粉丝列表](https://dataxapi.com/zh/apis/zhihu/users/followers/list/?ref=gh-zhihu-api) | 按主页地址里的用户名取一页关注该知乎用户的账号，每页 20 个：显示名、一句话介绍、头像、是不是机构号、粉丝数、回答数、文章数。 | $0.002 一次 | `zhihu.users.followers.list` |
| 账号 | [知乎用户资料](https://dataxapi.com/zh/apis/zhihu/users/get/?ref=gh-zhihu-api) | 按主页地址里的用户名取知乎用户资料：显示名、一句话介绍、是否认证、是不是机构号、粉丝数、回答数、文章数、IP 属地。 | $0.002 一次 | `zhihu.users.get` |
| 账号 | [知乎用户想法](https://dataxapi.com/zh/apis/zhihu/users/pins/list/?ref=gh-zhihu-api) | 按主页地址里的用户名取一页该知乎用户发的想法，从最新的开始：正文、图片、发布时间、点赞、评论、收藏、转发数。 | $0.002 一次 | `zhihu.users.pins.list` |
| 账号 | [知乎用户搜索](https://dataxapi.com/zh/apis/zhihu/users/search/?ref=gh-zhihu-api) | 按搜索词取一页知乎用户：显示名、是否认证、是不是机构号、粉丝数、回答数、文章数、获得的赞同数、最近一次发内容的时间。一句话介绍要看用户资料。 | $0.002 一次 | `zhihu.users.search` |
| 关键词 | [知乎搜索框联想词](https://dataxapi.com/zh/apis/zhihu/keywords/related/?ref=gh-zhihu-api) | 按关键词取知乎搜索框里输入这个词时给的联想词（下拉补全），按知乎列出的顺序排，一次约 10 个。只有词和名次，没有指数。 | $0.002 一次 | `zhihu.keywords.related` |
| 专栏 | [知乎专栏文章列表](https://dataxapi.com/zh/apis/zhihu/columns/articles/list/?ref=gh-zhihu-api) | 按专栏编号取一页知乎专栏里的文章：标题、正文、作者、发布时间、赞同数、评论数。 | $0.002 一次 | `zhihu.columns.articles.list` |
| 评论 | [知乎评论回复](https://dataxapi.com/zh/apis/zhihu/comments/replies/list/?ref=gh-zhihu-api) | 按一级评论的编号取一页它下面的回复：正文、回复者、点赞数、回复的是哪一条、IP 属地。 | $0.002 一次 | `zhihu.comments.replies.list` |
| 想法 | [知乎想法详情](https://dataxapi.com/zh/apis/zhihu/pins/get/?ref=gh-zhihu-api) | 按想法编号或链接取一条知乎想法：正文、图片、作者、发布时间、点赞、评论、收藏、转发数。 | $0.002 一次 | `zhihu.pins.get` |
| 问题 | [知乎问题回答](https://dataxapi.com/zh/apis/zhihu/questions/answers/list/?ref=gh-zhihu-api) | 按问题编号或链接取该知乎问题下排在最前的 20 条回答：正文、作者、赞同数、评论数、收藏数。 | $0.002 一次 | `zhihu.questions.answers.list` |
| 问题 | [知乎问题详情](https://dataxapi.com/zh/apis/zhihu/questions/get/?ref=gh-zhihu-api) | 按问题编号或链接取一个知乎问题：标题、补充说明、提问时间、回答数、关注数、浏览数。 | $0.002 一次 | `zhihu.questions.get` |
| 话题 | [知乎话题搜索](https://dataxapi.com/zh/apis/zhihu/topics/search/?ref=gh-zhihu-api) | 按搜索词取知乎上最相关的约 20 个话题：话题编号、名称、介绍、浏览数、问题数、关注人数。 | $0.002 一次 | `zhihu.topics.search` |
| 知乎直答 | [知乎直答回答与引文](https://dataxapi.com/zh/apis/zhihu/zhida/get/?ref=gh-zhihu-api) | 查看知乎直答怎样回答一个问题，取回来源、引用的原句和推荐追问。 | $0.00918 一次 | `zhihu.zhida.get` |

## 接进 AI（MCP）

一条命令接好的办法在[上面](#让-ai-直接用一条命令接好)。要自己配，先拿 Key。Claude Code：

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

```json
{
  "mcpServers": {
    "dataxapi": {
      "url": "https://api.dataxapi.com/mcp",
      "headers": {
        "Authorization": "Bearer dx_..."
      }
    }
  }
}
```

接上以后直接用中文问，比如：搜知乎上“第一台咖啡机怎么选”的回答，读赞最多的 5 篇，列出主要观点和分歧。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

### 知乎数据接口有哪些？问题、回答、评论怎么取

两条路：知乎数据开放平台有搜索、热榜和问题回答，按它的额度和价格走；第三方数据接口能读问题、回答全文、评论、专栏、想法和用户。DataXAPI 有十几个知乎接口，每次 $0.002 起，一把 Key，不用你的账号和 Cookie。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/zhihu-data-apis/?ref=gh-zhihu-api

### 知乎爬虫爬不了了怎么办

不再自己爬，有 2 条路：知乎数据开放平台，有搜索、热榜和问题回答，按它的额度和价格走；或者按次计费的数据接口。后者用 zhihu.posts.search 搜回答和文章，一页约 18 条，用 zhihu.questions.answers.list 取问题排在前面的 20 条回答和正文，每次 $0.002，一把 Key，不用你的账号和 Cookie。DataXAPI 有十几个知乎接口，一次 $0.002 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/zhihu-scraper-not-working/?ref=gh-zhihu-api

### 热榜 API：抖音热搜、微博热搜、知乎热榜、B站热门怎么用程序取

每个平台一个热榜接口，一次取整张榜：微博热搜 50 个词、知乎热榜、B站热搜和综合热门、抖音热搜榜、快手热榜、小红书热点。小红书仅提供创作灵感榜，搜索热榜 hot_search 因内容长期未更新暂停提供。微博、知乎、B站、抖音、快手每次 $0.002；不写代码的话，站上的免费热榜页标有读取时间。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/china-trending-api/?ref=gh-zhihu-api

### 知乎 x-zse-96 是什么

x-zse-96 是知乎网页版请求上带的签名请求头。我们没有查到知乎的公开说明，开源项目是给每个要签名的请求加上它。用数据接口不用自己处理：一个问题的回答一页 $0.002，你只带 Key 和问题。DataXAPI 有十几个知乎接口，一次 $0.002 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/zhihu-x-zse-96/?ref=gh-zhihu-api

### 知乎问题 ID、回答 ID 怎么找

问题编号是链接 zhihu.com/question/ 后面的数字；回答编号是 /answer/ 后面的数字；专栏文章是 zhuanlan.zhihu.com/p/ 后面的数字；用户是主页 zhihu.com/people/ 后面的用户名（url_token）。DataXAPI 的知乎接口收编号，也收原样粘贴的链接，每次 $0.002。DataXAPI 有十几个知乎接口，一次 $0.002 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/zhihu-question-answer-id/?ref=gh-zhihu-api

### 知乎 MCP：在 Claude、Cursor 里查知乎问答

DataXAPI 的 MCP 服务里有十几个知乎接口：搜回答和文章、问题和它的回答、评论和回复、专栏、想法、用户和热榜。接进 Claude、Cursor 或 ChatGPT 后用一句话查，每次 $0.002，不用你的知乎账号。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/zhihu-mcp/?ref=gh-zhihu-api

### 要不要平台账号、Cookie 或扫码？

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

### 调用出错扣钱吗？

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

### 数据有多新？

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

### 怎么翻页？

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## 相关仓库

- [social-media-export](https://github.com/data-x-api/social-media-export)：按关键词批量导出 15 个平台的帖子和评论，存成 CSV、JSON，断了接着取
- [social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天盯同行账号和关键词，日报推到飞书、企业微信、钉钉
- [hot-search-archive](https://github.com/data-x-api/hot-search-archive)：微博热搜历史，连同抖音、知乎、B 站、快手的热榜：每天存档，可以直接下载
- [wechat-mcp-no-login](https://github.com/data-x-api/wechat-mcp-no-login)：不用扫码的公众号 MCP
- [wechat-article-export](https://github.com/data-x-api/wechat-article-export)：公众号历史文章批量导出成 Markdown 和 CSV
- 其他平台的接口：[抖音](https://github.com/data-x-api/douyin-api)、[小红书](https://github.com/data-x-api/xiaohongshu-api)、[公众号和微信](https://github.com/data-x-api/wechat-api)、[视频号](https://github.com/data-x-api/wechat-channels-api)、[微博](https://github.com/data-x-api/weibo-api)、[B站](https://github.com/data-x-api/bilibili-api)、[快手](https://github.com/data-x-api/kuaishou-api)、[AI 回答](https://github.com/data-x-api/ai-answers-api)、[电商](https://github.com/data-x-api/ecommerce-data-api)、[TikTok](https://github.com/data-x-api/tiktok-api)、[X（推特）](https://github.com/data-x-api/x-twitter-api)、[YouTube](https://github.com/data-x-api/youtube-api)、[Reddit](https://github.com/data-x-api/reddit-api)、[Instagram](https://github.com/data-x-api/instagram-api)、[广告库](https://github.com/data-x-api/ad-library-api)
- [全部教程和问答](https://github.com/data-x-api/dataxapi/tree/main/docs/zh)

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 b69f90945cac4a0f、价格版本 202；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-zhihu-api) 为准。</sub>
