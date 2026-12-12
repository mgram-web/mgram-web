<p align="center">
  <a href="https://mgram.biz/en?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=banner"><img src="../assets/banner.png" alt="MGRAM" width="100%"></a>
</p>

<p align="center"><a href="https://mgram.biz/en?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=top">mgram.biz</a> &nbsp;·&nbsp; <a href="https://t.me/mgram?start=gh_p_en_top">@mgram</a> &nbsp;·&nbsp; <a href="https://t.me/mgram_channel">@mgram_channel</a> &nbsp;·&nbsp; <a href="https://api.mgram.biz/?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=top">API</a> &nbsp;·&nbsp; <a href="https://mgram-web.github.io/">Open source</a> &nbsp;·&nbsp; <a href="https://github.com/mgram-web/mgram-web/blob/main/README.md">Русский</a></p>

**An ad network inside Telegram.** We connect advertisers with the audiences of Telegram bots, groups and channels: advertisers pay only for results, owners get **70% of every placement**.

**Don't code?** Connect your bot by its token in @mgram and MGRAM does the rest: it finds advertisers, reviews the ads and shows them to your bot's users. You write no code and change nothing in the bot — [how it works](https://mgram.biz/en/blog/monetize-telegram-bot-without-code?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=nocode).

### For advertisers

- **Broadcasts** — your post arrives as a regular message from a bot the person already uses
- **Reply Ads** — a short ad right after a bot's answer or a message in a group
- **Channel ad line** — your link at the end of posts in connected channels
- **Subscribers and bot starts** — real people for a channel, bot or Mini App, paid per confirmed action

<a href="https://t.me/mgram?start=gh_p_en_adv">Launch a campaign →</a>

Or from an AI assistant: MGRAM connects to Claude, ChatGPT and Cursor as an MCP server — [`mcp.mgram.biz/mcp`](https://github.com/mgram-web/mgram-sdk/tree/main/mcp).

### For owners of bots, groups and channels

- **70%** of every ad in a bot or group, **60%** in a channel
- Force subscribe works **right after approval** — bots are accepted from 10 live users
- No spam in the chat: a Reply Ad in a group is seen only by the member who wrote
- You decide what runs: topics, manual approval

<a href="https://t.me/mgram?start=add_token-gh_p_en">Connect a bot →</a>

### For developers

Add monetization to your bot in a couple of lines with [mgram-sdk](https://github.com/mgram-web/mgram-sdk):

```python
gate = MgramGate(AsyncMgram(MGRAM_API_KEY))
gate.setup(dp)               # sponsor tasks before the bot's answer
await gate.show_ad(message)  # an ad after a useful answer
```

| | |
|---|---|
| Python | `pip install mgram-sdk` &nbsp;·&nbsp; [PyPI](https://pypi.org/project/mgram-sdk/) &nbsp;·&nbsp; [source](https://github.com/mgram-web/mgram-sdk) |
| JavaScript / TypeScript | `npm i mgram-sdk` &nbsp;·&nbsp; [npm](https://www.npmjs.com/package/mgram-sdk) &nbsp;·&nbsp; [source](https://github.com/mgram-web/mgram-js) |
| Go | `go get github.com/mgram-web/mgram-go` &nbsp;·&nbsp; [pkg.go.dev](https://pkg.go.dev/github.com/mgram-web/mgram-go) |
| AI assistants | `https://mcp.mgram.biz/mcp` &nbsp;·&nbsp; [MCP server](https://github.com/mgram-web/mgram-mcp) |

| Language | Bot template |
|---|---|
| Русский | [monetizaciya-telegram-bota](https://github.com/mgram-web/monetizaciya-telegram-bota) |
| English | [telegram-bot-monetization](https://github.com/mgram-web/telegram-bot-monetization) |
| Español | [monetizar-bot-telegram](https://github.com/mgram-web/monetizar-bot-telegram) |
| Português | [ganhar-dinheiro-bot-telegram](https://github.com/mgram-web/ganhar-dinheiro-bot-telegram) |
| Bahasa Indonesia | [monetisasi-bot-telegram](https://github.com/mgram-web/monetisasi-bot-telegram) |
| Türkçe | [telegram-bot-para-kazanma](https://github.com/mgram-web/telegram-bot-para-kazanma) |

[API](https://api.mgram.biz/?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=dev) &nbsp;·&nbsp; [OpenAPI](https://mgram.biz/openapi.json) &nbsp;·&nbsp; [Node.js examples](https://mgram.biz/en/developers?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=dev) &nbsp;·&nbsp; [API guide](https://mgram.biz/en/blog/telegram-bot-monetization-api?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=apiguide)

---

<p align="center"><b>1,500+</b> connected bots &nbsp;·&nbsp; <b>27.7M</b> delivered messages &nbsp;·&nbsp; <b>590K</b> ad impressions &nbsp;·&nbsp; <b>$7.9K</b> credited to owners</p>

<p align="center"><sub>As of December 2026 · live figures at <a href="https://mgram.biz/en?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=stats">mgram.biz</a> &nbsp;·&nbsp; <a href="mailto:support@mgram.biz">support@mgram.biz</a></sub></p>
