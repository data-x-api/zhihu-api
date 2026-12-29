# Zhihu API: the hot list, search, questions, answers, articles and comments

English | [简体中文](README.md)

The Zhihu API from DataXAPI searches Zhihu, the Chinese question-and-answer site, and reads questions, answers, articles, comments, the hot list and accounts as JSON. There are 19 endpoints from $0.002 a call, and you need no Zhihu account or cookie. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-zhihu-api) ($0.10 of free trial credit, up to 50 calls here, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-zhihu-api) · [Prices](https://dataxapi.com/pricing/?ref=gh-zhihu-api) · [Connect your AI in one command](#let-your-ai-use-it-one-command)

## What you can do

| Task | Endpoint | Price | Guide |
|---|---|---|---|
| The Zhihu hot list now | [`zhihu.trends.list`](https://dataxapi.com/apis/zhihu/trends/list/?ref=gh-zhihu-api) | $0.002 a call |  |
| Search questions, answers and articles | [`zhihu.posts.search`](https://dataxapi.com/apis/zhihu/posts/search/?ref=gh-zhihu-api) | $0.002 a call | [Read](https://dataxapi.com/guides/zhihu-api-python/) |
| Read one answer in full | [`zhihu.answers.get`](https://dataxapi.com/apis/zhihu/answers/get/?ref=gh-zhihu-api) | $0.002 a call | [Read](https://dataxapi.com/guides/zhihu-api-python/) |
| Read one article in full | [`zhihu.articles.get`](https://dataxapi.com/apis/zhihu/articles/get/?ref=gh-zhihu-api) | $0.002 a call |  |
| Export the comments under an answer | [`zhihu.answers.comments.list`](https://dataxapi.com/apis/zhihu/answers/comments/list/?ref=gh-zhihu-api) | $0.002 a call |  |
| Answers of an account | [`zhihu.users.answers.list`](https://dataxapi.com/apis/zhihu/users/answers/list/?ref=gh-zhihu-api) | $0.002 a call |  |

## Let your AI use it: one command

Works for Claude Code, Codex, Cursor and WorkBuddy. [Sign up](https://dataxapi.com/signin/?button=gh-zhihu-api) (free trial, no card), install Node.js 20 or later, open the client once and quit it, then run:

```bash
npx -y dataxapi@latest connect
```

Check the code in your browser and approve. There is no key to copy. It backs up your config and adds only the DataXAPI entry; add `--undo` to remove it. Open the client again and ask:

> What do people on Zhihu say when asked which coffee machine to buy? Give me the main arguments.

Looking up endpoints and prices is free, so you can have it quote first. For other clients, see [manual setup](#use-it-in-claude-cursor-or-chatgpt-mcp).

## Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-zhihu-api), put it in `DATAXAPI_API_KEY`, then:

```bash
# Zhihu content search: $0.002 a call
curl -G "https://api.dataxapi.com/v1/zhihu/posts/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=咖啡机推荐'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.zhihu.posts.search(query="咖啡机推荐")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

## What you get

A real call of 2026-12-25, `zhihu.trends.list`: 30 items for $0.002. Some of them:

| Rank | Content | Heat |
|---:|---|---:|
| 2 | 如何看待Deepseek拿着最少的卡却被抱着最大的期望？ | 4,030,000 |
| 5 | 东北方言“干啥”，是否已经在全国范围替代了“干什么”、“做什么”？ | 1,970,000 |
| 6 | 雷军称手机市场竞争难度远超汽车，厂商市场份额相差无几，为什么手机行业这么… | 1,850,000 |
| 9 | 持续低温广东人仍坚持天天洗澡，这一习惯背后有哪些现实考量？ | 1,250,000 |
| 27 | 炖鸡汤怎么做才好吃？ | 710,000 |

Fields of each item: `id`, `name`, `rank`, `heat`.

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

## All 19 endpoints

| Group | Endpoint | What you get | Price | ID |
|---|---|---|---|---|
| Posts | [Zhihu content search](https://dataxapi.com/apis/zhihu/posts/search/?ref=gh-zhihu-api) | Get a page of Zhihu answers and articles matching a search; either kind alone, by relevance, newest or most upvoted. | $0.002 a call | `zhihu.posts.search` |
| Questions | [Zhihu question answers](https://dataxapi.com/apis/zhihu/questions/answers/list/?ref=gh-zhihu-api) | Get the first 20 answers to a Zhihu question by ID or link, in Zhihu's own order: text, author, upvotes, comment and save counts. | $0.002 a call | `zhihu.questions.answers.list` |
| Questions | [Zhihu question detail](https://dataxapi.com/apis/zhihu/questions/get/?ref=gh-zhihu-api) | Get one Zhihu question by ID or link: title, details, when it was asked, answer, follower and view counts. | $0.002 a call | `zhihu.questions.get` |
| Answers | [Zhihu answer detail](https://dataxapi.com/apis/zhihu/answers/get/?ref=gh-zhihu-api) | Get one Zhihu answer by ID or link: its question, text, author, time posted. | $0.002 a call | `zhihu.answers.get` |
| Answers | [Zhihu answer comments](https://dataxapi.com/apis/zhihu/answers/comments/list/?ref=gh-zhihu-api) | Get a page of comments on a Zhihu answer: text, commenter, likes, reply count, time posted, IP location. | $0.002 a call | `zhihu.answers.comments.list` |
| Accounts | [Zhihu user answers](https://dataxapi.com/apis/zhihu/users/answers/list/?ref=gh-zhihu-api) | Get a page of the answers a Zhihu user has written, newest first. | $0.002 a call | `zhihu.users.answers.list` |
| Accounts | [Zhihu user articles](https://dataxapi.com/apis/zhihu/users/articles/list/?ref=gh-zhihu-api) | Get a page of the column articles a Zhihu user has written, newest first. | $0.002 a call | `zhihu.users.articles.list` |
| Accounts | [Zhihu user followers](https://dataxapi.com/apis/zhihu/users/followers/list/?ref=gh-zhihu-api) | Get a page of the accounts following a Zhihu user, 20 a page: name, headline, avatar, whether an organisation, follower count, answer and article counts. | $0.002 a call | `zhihu.users.followers.list` |
| Accounts | [Zhihu user profile](https://dataxapi.com/apis/zhihu/users/get/?ref=gh-zhihu-api) | Get a Zhihu user's profile by the handle in its address: name, headline, follower count, answer and article counts. It also says whether the user is verified or an organisation, and the IP location. | $0.002 a call | `zhihu.users.get` |
| Accounts | [Zhihu user pins](https://dataxapi.com/apis/zhihu/users/pins/list/?ref=gh-zhihu-api) | Get a page of the pins (short posts) a Zhihu user has posted, newest first: text, pictures, time posted, likes, comments, saves, reposts. | $0.002 a call | `zhihu.users.pins.list` |
| Accounts | [Zhihu user search](https://dataxapi.com/apis/zhihu/users/search/?ref=gh-zhihu-api) | Get a page of Zhihu users matching a search: name, follower count, answer and article counts. Each also says whether verified, whether an organisation, upvotes received and when they last posted. The headline is in the profile. | $0.002 a call | `zhihu.users.search` |
| Comments | [Zhihu comment replies](https://dataxapi.com/apis/zhihu/comments/replies/list/?ref=gh-zhihu-api) | Get a page of the replies under a top-level Zhihu comment: text, replier, likes, which comment each answers. Each reply also gives its IP location. | $0.002 a call | `zhihu.comments.replies.list` |
| Trends and hot lists | [Zhihu hot list](https://dataxapi.com/apis/zhihu/trends/list/?ref=gh-zhihu-api) | Get Zhihu's hot list: the questions on it, their rank, heat (approximate), answer and follower counts, when each was asked, its summary and picture; an entry's ID is its question's. | $0.002 a call | `zhihu.trends.list` |
| Articles | [Zhihu article detail](https://dataxapi.com/apis/zhihu/articles/get/?ref=gh-zhihu-api) | Get one Zhihu column article by ID or link: title, text, author, upvotes, comment count, topics. | $0.002 a call | `zhihu.articles.get` |
| Search keywords | [Zhihu search suggestions](https://dataxapi.com/apis/zhihu/keywords/related/?ref=gh-zhihu-api) | Get the suggestions Zhihu's search box lists as a keyword is typed into it (autocomplete), in the order it lists them, about 10 at a time. The words and their places only, with no index. | $0.002 a call | `zhihu.keywords.related` |
| Columns | [Zhihu column articles](https://dataxapi.com/apis/zhihu/columns/articles/list/?ref=gh-zhihu-api) | Get a page of the articles in a Zhihu column by the column's ID: title, text, author, time published, upvotes, comment count. | $0.002 a call | `zhihu.columns.articles.list` |
| Pins (short posts) | [Zhihu pin detail](https://dataxapi.com/apis/zhihu/pins/get/?ref=gh-zhihu-api) | Get one Zhihu pin (short post) by ID or link: text, pictures, author, time posted, likes, comments, saves, reposts. | $0.002 a call | `zhihu.pins.get` |
| Topics | [Zhihu topic search](https://dataxapi.com/apis/zhihu/topics/search/?ref=gh-zhihu-api) | Search Zhihu topics by terms, the 20 or so that match best: the topic's ID, name, introduction, views, questions and followers. | $0.002 a call | `zhihu.topics.search` |
| Zhida answers | [Zhihu Zhida answers and quotes](https://dataxapi.com/apis/zhihu/zhida/get/?ref=gh-zhihu-api) | Read a Zhihu Zhida answer with its sources, quoted passages and suggested follow-ups. | $0.00918 a call | `zhihu.zhida.get` |

## Use it in Claude, Cursor or ChatGPT (MCP)

The one-command way is [above](#let-your-ai-use-it-one-command). To set it up by hand, get a key first. Claude Code:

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

## Questions

### Do I need a Zhihu account?

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

### How is this different from Zhihu's own data platform?

[Zhihu's platform](https://developer.zhihu.com/) has search, a hot list and question answers, each under its own quota; [question answers](https://developer.zhihu.com/docs?key=question_answers) share a default of 100 a day. DataXAPI also reads articles, comments, columns and accounts, and a page of search results is $0.002.

### My Zhihu scraper stopped working: what now?

2 routes need no scraper: Zhihu's own data platform, with search, a hot list and question answers under its own quotas, or a per-call data API. On the second, zhihu.posts.search gives about 18 answers and articles a page and zhihu.questions.answers.list the first 20 answers to a question with their text, each at $0.002, with one key and no account or cookie of yours. DataXAPI reads Zhihu with 10+ endpoints, from $0.002 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/zhihu-scraper-not-working/?ref=gh-zhihu-api

### Zhihu MCP server for Claude and Cursor

DataXAPI's MCP server has 10+ Zhihu endpoints: search of answers and articles, questions and their answers, comments and replies, columns, pins, users and the hot list. In Claude, Cursor or ChatGPT you ask in a sentence at $0.002 a call, with no Zhihu account of yours. The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/zhihu-mcp/?ref=gh-zhihu-api

### Am I charged when a call fails?

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

### How do I get the next page?

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

## Related repositories

- [social-media-export](https://github.com/data-x-api/social-media-export): export posts and comments from 15 platforms by keyword to CSV and JSON
- [social-media-monitor](https://github.com/data-x-api/social-media-monitor): watch accounts and keywords every day, reports to Slack or Discord
- [hot-search-archive](https://github.com/data-x-api/hot-search-archive): the hot search lists of Weibo, Douyin, Zhihu, Bilibili and Kuaishou, archived every day, free to download
- [wechat-mcp-no-login](https://github.com/data-x-api/wechat-mcp-no-login): a WeChat Official Accounts MCP server that needs no login
- [wechat-article-export](https://github.com/data-x-api/wechat-article-export): export WeChat Official Account articles to Markdown and CSV
- Other platforms: [Douyin](https://github.com/data-x-api/douyin-api), [Xiaohongshu (RedNote)](https://github.com/data-x-api/xiaohongshu-api), [WeChat](https://github.com/data-x-api/wechat-api), [WeChat Channels](https://github.com/data-x-api/wechat-channels-api), [Weibo](https://github.com/data-x-api/weibo-api), [Bilibili](https://github.com/data-x-api/bilibili-api), [Kuaishou](https://github.com/data-x-api/kuaishou-api), [AI answers](https://github.com/data-x-api/ai-answers-api), [E-commerce](https://github.com/data-x-api/ecommerce-data-api), [TikTok](https://github.com/data-x-api/tiktok-api), [X (Twitter)](https://github.com/data-x-api/x-twitter-api), [YouTube](https://github.com/data-x-api/youtube-api), [Reddit](https://github.com/data-x-api/reddit-api), [Instagram](https://github.com/data-x-api/instagram-api), [Ad libraries](https://github.com/data-x-api/ad-library-api)
- [Guides and every endpoint's page](https://github.com/data-x-api/dataxapi)

## License

MIT

<sub>Endpoints and prices from the DataXAPI catalog 567d45f03acc203c, price book 192; [dataxapi.com/apis](https://dataxapi.com/apis/?ref=gh-zhihu-api) has the current ones.</sub>
