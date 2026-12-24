# 知乎数据接口（Zhihu API）：问题、回答、文章、评论、热榜、用户

**知乎数据 API · 知乎回答采集 · 知乎热榜 · 知乎文章和评论 · 知乎用户**

这个仓库是 [DataXAPI](https://dataxapi.com/zh/?ref=gh-zhihu-api) 的知乎接口说明和能直接跑的脚本：19 个接口，一把 Key，按次付费，$0.002 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：试用最多 333 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-zhihu-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-zhihu-api) · [接进 AI（MCP）](#接进-aimcp) · [English](#english)

最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 全部 19 个接口

### 内容

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [知乎内容搜索](https://dataxapi.com/zh/apis/zhihu/posts/search/?ref=gh-zhihu-api) | 按搜索词取一页知乎的回答和文章，可只要其中一种，可按相关、最新或最多赞同排。 | $0.002 一次 | `zhihu.posts.search` |

### 回答

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [知乎回答评论](https://dataxapi.com/zh/apis/zhihu/answers/comments/list/?ref=gh-zhihu-api) | 按回答编号取一页知乎评论：正文、评论者、点赞数、回复数、发布时间、IP 属地。 | $0.002 一次 | `zhihu.answers.comments.list` |
| [知乎回答详情](https://dataxapi.com/zh/apis/zhihu/answers/get/?ref=gh-zhihu-api) | 按回答编号或链接取一条知乎回答：所属问题、正文、作者、发布时间。 | $0.002 一次 | `zhihu.answers.get` |

### 文章

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [知乎文章详情](https://dataxapi.com/zh/apis/zhihu/articles/get/?ref=gh-zhihu-api) | 按文章编号或链接取一篇知乎专栏文章：标题、正文、作者、赞同数、评论数、话题。 | $0.002 一次 | `zhihu.articles.get` |

### 关键词

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [知乎搜索框联想词](https://dataxapi.com/zh/apis/zhihu/keywords/related/?ref=gh-zhihu-api) | 按关键词取知乎搜索框里输入这个词时给的联想词（下拉补全），按知乎列出的顺序排，一次约 10 个。只有词和名次，没有指数。 | $0.002 一次 | `zhihu.keywords.related` |

### 专栏

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [知乎专栏文章列表](https://dataxapi.com/zh/apis/zhihu/columns/articles/list/?ref=gh-zhihu-api) | 按专栏编号取一页知乎专栏里的文章：标题、正文、作者、发布时间、赞同数、评论数。 | $0.002 一次 | `zhihu.columns.articles.list` |

### 评论

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [知乎评论回复](https://dataxapi.com/zh/apis/zhihu/comments/replies/list/?ref=gh-zhihu-api) | 按一级评论的编号取一页它下面的回复：正文、回复者、点赞数、回复的是哪一条、IP 属地。 | $0.002 一次 | `zhihu.comments.replies.list` |

### 想法

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [知乎想法详情](https://dataxapi.com/zh/apis/zhihu/pins/get/?ref=gh-zhihu-api) | 按想法编号或链接取一条知乎想法：正文、图片、作者、发布时间、点赞、评论、收藏、转发数。 | $0.002 一次 | `zhihu.pins.get` |

### 问题

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [知乎问题回答](https://dataxapi.com/zh/apis/zhihu/questions/answers/list/?ref=gh-zhihu-api) | 按问题编号或链接取该知乎问题下排在最前的 20 条回答：正文、作者、赞同数、评论数、收藏数；不翻页。 | $0.002 一次 | `zhihu.questions.answers.list` |
| [知乎问题详情](https://dataxapi.com/zh/apis/zhihu/questions/get/?ref=gh-zhihu-api) | 按问题编号或链接取一个知乎问题：标题、补充说明、提问时间、回答数、关注数、浏览数。 | $0.002 一次 | `zhihu.questions.get` |

### 热榜和趋势

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [知乎热榜](https://dataxapi.com/zh/apis/zhihu/trends/list/?ref=gh-zhihu-api) | 取知乎热榜：上榜的问题、名次、热度（约数）、回答数、关注数、提问时间、摘要和配图；编号可直接用来取问题详情。 | $0.002 一次 | `zhihu.trends.list` |

### 账号

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [知乎用户回答](https://dataxapi.com/zh/apis/zhihu/users/answers/list/?ref=gh-zhihu-api) | 按主页地址里的用户名取一页该知乎用户写的回答，从最新的开始。 | $0.002 一次 | `zhihu.users.answers.list` |
| [知乎用户文章](https://dataxapi.com/zh/apis/zhihu/users/articles/list/?ref=gh-zhihu-api) | 按主页地址里的用户名取一页该知乎用户写的专栏文章，从最新的开始。 | $0.002 一次 | `zhihu.users.articles.list` |
| [知乎用户粉丝列表](https://dataxapi.com/zh/apis/zhihu/users/followers/list/?ref=gh-zhihu-api) | 按主页地址里的用户名取一页关注该知乎用户的账号，每页 20 个：显示名、一句话介绍、头像、是不是机构号、粉丝数、回答数、文章数。 | $0.002 一次 | `zhihu.users.followers.list` |
| [知乎用户资料](https://dataxapi.com/zh/apis/zhihu/users/get/?ref=gh-zhihu-api) | 按主页地址里的用户名取知乎用户资料：显示名、一句话介绍、是否认证、是不是机构号、粉丝数、回答数、文章数、IP 属地。 | $0.002 一次 | `zhihu.users.get` |
| [知乎用户想法](https://dataxapi.com/zh/apis/zhihu/users/pins/list/?ref=gh-zhihu-api) | 按主页地址里的用户名取一页该知乎用户发的想法，从最新的开始：正文、图片、发布时间、点赞、评论、收藏、转发数。 | $0.002 一次 | `zhihu.users.pins.list` |
| [知乎用户搜索](https://dataxapi.com/zh/apis/zhihu/users/search/?ref=gh-zhihu-api) | 按搜索词取一页知乎用户：显示名、是否认证、是不是机构号、粉丝数、回答数、文章数、获得的赞同数、最近一次发内容的时间。一句话介绍要看用户资料。 | $0.002 一次 | `zhihu.users.search` |

### 话题

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [知乎话题搜索](https://dataxapi.com/zh/apis/zhihu/topics/search/?ref=gh-zhihu-api) | 按搜索词取知乎上最相关的约 20 个话题：话题编号、名称、介绍、浏览数、问题数、关注人数。 | $0.002 一次 | `zhihu.topics.search` |

### zhida

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [知乎直答回答与引文](https://dataxapi.com/zh/apis/zhihu/zhida/get/?ref=gh-zhihu-api) | 查看知乎直答怎样回答一个问题，取回来源、引用的原句和推荐追问。 | $0.00918 一次 | `zhihu.zhida.get` |

## 真实返回长什么样

**知乎内容搜索**（`zhihu.posts.search`，参数 `{"query":"咖啡机推荐"}`），录下的真实返回，个人信息换成了 …：

```json
{
  "data": {
    "items": [
      {
        "id": "…",
        "url": "https://example.com/…",
        "type": "article",
        "title": "…",
        "text": "…",
        "published_at": "2026-03-03T08:11:12.000Z",
        "author": {
          "id": "…",
          "username": "…",
          "name": "…",
          "avatar_url": "https://example.com/…",
          "followers": 10699
        },
        "metrics": {
          "likes": 224,
          "comments": 3,
          "favorites": 0
        },
        "post_id": null,
        "parent_id": null
      }
    ]
  },
  "page": {
    "next_cursor": "example-cursor-1",
    "cursor_expires_at": "2026-10-12T20:18:45.000Z",
    "has_more": true,
    "returned": 17
  }
}
```

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 快速开始

1. [拿一把 Key](https://dataxapi.com/zh/signin/?button=gh-zhihu-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
curl -G "https://api.dataxapi.com/v1/zhihu/posts/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=咖啡机推荐'
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 咖啡机推荐` |

## 接进 AI（MCP）

Claude Code：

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

接上以后直接用中文问，比如“帮我看看这个关键词最近一个月在抖音上的热度”。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

**要不要平台账号、Cookie 或扫码？**

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

**调用出错扣钱吗？**

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

**数据有多新？**

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

**怎么翻页？**

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## English

The Zhihu API from DataXAPI searches Zhihu, the Chinese question-and-answer site, and reads questions, answers, articles, comments, the hot list and accounts as JSON. There are 19 endpoints from $0.002 a call, and you need no Zhihu account or cookie. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-zhihu-api) (free trial of up to 333 calls, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-zhihu-api) · [Prices](https://dataxapi.com/prices.json?ref=gh-zhihu-api)

### All 19 endpoints

#### Posts

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Zhihu content search](https://dataxapi.com/apis/zhihu/posts/search/?ref=gh-zhihu-api) | Get a page of Zhihu answers and articles matching a search; either kind alone, by relevance, newest or most upvoted. | $0.002 a call | `zhihu.posts.search` |

#### Questions

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Zhihu question answers](https://dataxapi.com/apis/zhihu/questions/answers/list/?ref=gh-zhihu-api) | Get the first 20 answers to a Zhihu question by ID or link, in Zhihu's own order: text, author, upvotes, comment and save counts. One page only. | $0.002 a call | `zhihu.questions.answers.list` |
| [Zhihu question detail](https://dataxapi.com/apis/zhihu/questions/get/?ref=gh-zhihu-api) | Get one Zhihu question by ID or link: title, details, when it was asked, answer, follower and view counts. | $0.002 a call | `zhihu.questions.get` |

#### Answers

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Zhihu answer comments](https://dataxapi.com/apis/zhihu/answers/comments/list/?ref=gh-zhihu-api) | Get a page of comments on a Zhihu answer: text, commenter, likes, reply count, time posted, IP location. | $0.002 a call | `zhihu.answers.comments.list` |
| [Zhihu answer detail](https://dataxapi.com/apis/zhihu/answers/get/?ref=gh-zhihu-api) | Get one Zhihu answer by ID or link: its question, text, author, time posted. | $0.002 a call | `zhihu.answers.get` |

#### Accounts

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Zhihu user answers](https://dataxapi.com/apis/zhihu/users/answers/list/?ref=gh-zhihu-api) | Get a page of the answers a Zhihu user has written, newest first. | $0.002 a call | `zhihu.users.answers.list` |
| [Zhihu user articles](https://dataxapi.com/apis/zhihu/users/articles/list/?ref=gh-zhihu-api) | Get a page of the column articles a Zhihu user has written, newest first. | $0.002 a call | `zhihu.users.articles.list` |
| [Zhihu user followers](https://dataxapi.com/apis/zhihu/users/followers/list/?ref=gh-zhihu-api) | Get a page of the accounts following a Zhihu user, 20 a page: name, headline, avatar, whether an organisation, follower count, answer and article counts. | $0.002 a call | `zhihu.users.followers.list` |
| [Zhihu user profile](https://dataxapi.com/apis/zhihu/users/get/?ref=gh-zhihu-api) | Get a Zhihu user's profile by the handle in its address: name, headline, follower count, answer and article counts. It also says whether the user is verified or an organisation, and the IP location. | $0.002 a call | `zhihu.users.get` |
| [Zhihu user pins](https://dataxapi.com/apis/zhihu/users/pins/list/?ref=gh-zhihu-api) | Get a page of the pins (short posts) a Zhihu user has posted, newest first: text, pictures, time posted, likes, comments, saves, reposts. | $0.002 a call | `zhihu.users.pins.list` |
| [Zhihu user search](https://dataxapi.com/apis/zhihu/users/search/?ref=gh-zhihu-api) | Get a page of Zhihu users matching a search: name, follower count, answer and article counts. Each also says whether verified, whether an organisation, upvotes received and when they last posted. The headline is in the profile. | $0.002 a call | `zhihu.users.search` |

#### Comments

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Zhihu comment replies](https://dataxapi.com/apis/zhihu/comments/replies/list/?ref=gh-zhihu-api) | Get a page of the replies under a top-level Zhihu comment: text, replier, likes, which comment each answers. Each reply also gives its IP location. | $0.002 a call | `zhihu.comments.replies.list` |

#### Articles

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Zhihu article detail](https://dataxapi.com/apis/zhihu/articles/get/?ref=gh-zhihu-api) | Get one Zhihu column article by ID or link: title, text, author, upvotes, comment count, topics. | $0.002 a call | `zhihu.articles.get` |

#### Search keywords

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Zhihu search suggestions](https://dataxapi.com/apis/zhihu/keywords/related/?ref=gh-zhihu-api) | Get the suggestions Zhihu's search box lists as a keyword is typed into it (autocomplete), in the order it lists them, about 10 at a time. The words and their places only, with no index. | $0.002 a call | `zhihu.keywords.related` |

#### Columns

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Zhihu column articles](https://dataxapi.com/apis/zhihu/columns/articles/list/?ref=gh-zhihu-api) | Get a page of the articles in a Zhihu column by the column's ID: title, text, author, time published, upvotes, comment count. | $0.002 a call | `zhihu.columns.articles.list` |

#### Pins (short posts)

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Zhihu pin detail](https://dataxapi.com/apis/zhihu/pins/get/?ref=gh-zhihu-api) | Get one Zhihu pin (short post) by ID or link: text, pictures, author, time posted, likes, comments, saves, reposts. | $0.002 a call | `zhihu.pins.get` |

#### Trends and hot lists

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Zhihu hot list](https://dataxapi.com/apis/zhihu/trends/list/?ref=gh-zhihu-api) | Get Zhihu's hot list: the questions on it, their rank, heat (approximate), answer and follower counts, when each was asked, its summary and picture; an entry's ID is its question's. | $0.002 a call | `zhihu.trends.list` |

#### Topics

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Zhihu topic search](https://dataxapi.com/apis/zhihu/topics/search/?ref=gh-zhihu-api) | Search Zhihu topics by terms, the 20 or so that match best: the topic's ID, name, introduction, views, questions and followers. | $0.002 a call | `zhihu.topics.search` |

#### Zhida answers

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Zhihu Zhida answers and quotes](https://dataxapi.com/apis/zhihu/zhida/get/?ref=gh-zhihu-api) | Read a Zhihu Zhida answer with its sources, quoted passages and suggested follow-ups. | $0.00918 a call | `zhihu.zhida.get` |

### Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-zhihu-api), then:

```bash
export DATAXAPI_API_KEY=dx_...
curl -G "https://api.dataxapi.com/v1/zhihu/posts/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=咖啡机推荐'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # reads DATAXAPI_API_KEY
result = dx.zhihu.posts.search(query="咖啡机推荐")
print(result["data"])
```

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

### Use it in Claude, Cursor or ChatGPT (MCP)

Claude Code:

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor, in `~/.cursor/mcp.json`:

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

ChatGPT and Claude on the web or desktop: add a custom connector with the address `https://api.dataxapi.com/mcp` and sign in to DataXAPI when asked. No key to paste.

Then ask in plain words, for example: "What do people on Zhihu say when asked which coffee machine to buy? Give me the main arguments." Your AI can look up endpoints and prices free before it spends anything.

### Questions

**Do I need a Zhihu account?**

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

**Am I charged when a call fails?**

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

**How do I get the next page?**

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

**How is this different from Zhihu's own data platform?**

[Zhihu's platform](https://developer.zhihu.com/) has search, a hot list and question answers, each under its own quota; [question answers](https://developer.zhihu.com/docs?key=question_answers) share a default of 100 a day. DataXAPI also reads articles, comments, columns and accounts, and a page of search results is $0.002.

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 3e91a9267e4d952f、价格版本 133；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-zhihu-api) 为准。</sub>
