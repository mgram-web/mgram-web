<p align="center">[Русский](https://github.com/mgram-web/mgram-web/blob/main/README.md) · **English**</p>

<p align="center">
  <a href="https://mgram.biz/en?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=banner"><img src="../assets/banner.png" alt="MGRAM" width="100%"></a>
</p>

<p align="center">
  <a href="https://mgram.biz/en?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=badge"><img alt="mgram.biz" src="https://img.shields.io/badge/mgram.biz-f2c94c?style=for-the-badge&labelColor=111111"></a>
  <a href="https://t.me/mgram?start=gh_p_en_badge"><img alt="@mgram" src="https://img.shields.io/badge/@mgram-f2c94c?style=for-the-badge&labelColor=111111&logo=telegram&logoColor=white"></a>
  <a href="https://t.me/mgram_channel"><img alt="@mgram_channel" src="https://img.shields.io/badge/@mgram__channel-f2c94c?style=for-the-badge&labelColor=111111&logo=telegram&logoColor=white"></a>
  <a href="https://api.mgram.biz/?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=badge"><img alt="API" src="https://img.shields.io/badge/API-api.mgram.biz-f2c94c?style=for-the-badge&labelColor=111111"></a>
</p>

## Hi! We are MGRAM 👋

**An ad network inside Telegram.** We connect advertisers with the audiences of Telegram bots, groups and channels: advertisers pay only for results, owners get **70% of every placement**.

<table>
<tr>
<td width="50%" valign="top">

### 📣 For advertisers

- **Broadcasts** — your post arrives as a regular message from a bot the person already uses
- **Reply Ads** — a short ad right after a bot's answer or a message in a group
- **Channel ad line** — your link at the end of posts in connected channels
- **Subscribers and bot starts** — real people for a channel, bot or Mini App, paid per confirmed action
- Filters: topics, countries and regions, language, Premium

**[Launch a campaign →](https://t.me/mgram?start=gh_p_en_adv)**

</td>
<td width="50%" valign="top">

### 💰 For owners of bots, groups and channels

- **70%** of every ad in a bot or group, **60%** in a channel
- Force subscribe works **from the first user**
- No spam in the chat: a Reply Ad in a group is seen only by the member who wrote
- You decide what runs: topics, manual approval
- Payouts in USDT, no documents

**[Connect a bot →](https://t.me/mgram?start=add_token-gh_p_en)**

</td>
</tr>
</table>

## 🧑‍💻 For developers

Add monetization to your bot in a couple of lines with [**mgram-sdk**](https://github.com/mgram-web/mgram-sdk/blob/main/README.en.md):

```python
from mgram_sdk import AsyncMgram
from mgram_sdk.aiogram import MgramGate

gate = MgramGate(AsyncMgram(MGRAM_API_KEY))
gate.setup(dp)               # sponsor tasks before the bot's answer
await gate.show_ad(message)  # an ad after a useful answer
```

| | |
|---|---|
| 📦 **[mgram-sdk](https://github.com/mgram-web/mgram-sdk/blob/main/README.en.md)** | Python module: aiogram 3, python-telegram-bot, webhooks, sync and async client |
| 🧪 **[telegram-bot-monetization](https://github.com/mgram-web/telegram-bot-monetization)** | Ready-made bot monetization examples |
| 📚 **[API](https://api.mgram.biz/?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=dev)** | 29 methods: tasks, Reply Ads, stats, webhooks, Partner API for bot builders |
| 🧾 **[OpenAPI](https://mgram.biz/openapi.json)** | Machine-readable API for code generators and AI assistants |
| 🌍 **[Node.js examples](https://mgram.biz/en/developers?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=dev)** | grammY, Telegraf, Mini App |

## 🌍 Bot templates in 6 languages

| Language | Repository | Inside |
|---|---|---|
| 🇷🇺 Русский | [monetizaciya-telegram-bota](https://github.com/mgram-web/monetizaciya-telegram-bota) | aiogram 3 bot template, force subscribe, Reply Ads, tests |
| 🇬🇧 English | [telegram-bot-monetization](https://github.com/mgram-web/telegram-bot-monetization) | aiogram 3 bot template, force subscribe, Reply Ads, tests |
| 🇪🇸 Español | [monetizar-bot-telegram](https://github.com/mgram-web/monetizar-bot-telegram) | aiogram 3 bot template, force subscribe, Reply Ads, tests |
| 🇧🇷 Português | [ganhar-dinheiro-bot-telegram](https://github.com/mgram-web/ganhar-dinheiro-bot-telegram) | aiogram 3 bot template, force subscribe, Reply Ads, tests |
| 🇮🇩 Bahasa Indonesia | [monetisasi-bot-telegram](https://github.com/mgram-web/monetisasi-bot-telegram) | aiogram 3 bot template, force subscribe, Reply Ads, tests |
| 🇹🇷 Türkçe | [telegram-bot-para-kazanma](https://github.com/mgram-web/telegram-bot-para-kazanma) | aiogram 3 bot template, force subscribe, Reply Ads, tests |

## 📊 MGRAM in numbers

<table>
<tr>
<td align="center"><h3>1,500+</h3>connected bots</td>
<td align="center"><h3>27.7M</h3>delivered messages</td>
<td align="center"><h3>590K</h3>ad impressions</td>
<td align="center"><h3>$7.9K</h3>credited to owners</td>
</tr>
</table>

<sub>As of December 2026 · live figures at <a href="https://mgram.biz/en?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=stats">mgram.biz</a></sub>

## 🔗 Links

✉️ [support@mgram.biz](mailto:support@mgram.biz) · [Website](https://mgram.biz/en?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=links) · [Bot @mgram](https://t.me/mgram?start=gh_p_en_links) · [News](https://t.me/mgram_channel) · [Chat](https://t.me/mgram_chat) · [Pricing](https://mgram.biz/en/pricing?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=links) · [Knowledge base](https://mgram.biz/docs?lang=en&utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=links) · [Bot catalog](https://mgram.biz/en/catalog?utm_source=github&utm_medium=mgram-web&utm_campaign=en&utm_content=links)
