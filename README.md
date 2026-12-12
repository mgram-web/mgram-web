<p align="center">
  <a href="https://mgram.biz/?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=banner"><img src="assets/banner.png" alt="MGRAM" width="100%"></a>
</p>

<p align="center"><a href="https://mgram.biz/?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=top">mgram.biz</a> &nbsp;·&nbsp; <a href="https://t.me/mgram?start=gh_p_ru_top">@mgram</a> &nbsp;·&nbsp; <a href="https://t.me/mgram_channel">@mgram_channel</a> &nbsp;·&nbsp; <a href="https://api.mgram.biz/?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=top">API</a> &nbsp;·&nbsp; <a href="https://mgram-web.github.io/ru/">Открытый код</a> &nbsp;·&nbsp; <a href="https://github.com/mgram-web/mgram-web/blob/main/docs/README.en.md">English</a></p>

**Рекламная сеть внутри Telegram.** Соединяем рекламодателей с аудиторией Telegram-ботов, групп и каналов: рекламодатели платят только за результат, владельцы площадок получают **70% от каждого размещения**.

**Не программируете?** Подключите бота по токену в @mgram, остальное MGRAM сделает сам: найдёт рекламодателей, проверит рекламу и покажет её пользователям бота. Код писать и что-то менять в боте не нужно — [как это работает](https://mgram.biz/blog/monetizaciya-telegram-bota-bez-koda?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=nocode).

### Рекламодателям

- **Рассылки** — пост приходит обычным сообщением от бота, которым человек уже пользуется
- **Показы** — короткая реклама сразу после ответа бота или сообщения в группе
- **Строка в каналах** — ваша ссылка в конце постов подключённых каналов
- **Подписчики и запуски** — живые люди в канал, бота или Mini App, оплата за подтверждённое действие

<a href="https://t.me/mgram?start=gh_p_ru_adv">Запустить рекламу →</a>

Или из ИИ-ассистента: MGRAM подключается к Claude, ChatGPT и Cursor как MCP-сервер — [`mcp.mgram.biz/mcp`](https://github.com/mgram-web/mgram-sdk/tree/main/mcp).

### Владельцам ботов, групп и каналов

- **70%** от каждой рекламы в боте или группе, **60%** — в канале
- Обязательная подписка работает **сразу после проверки** — ботов принимаем от 10 живых пользователей
- Реклама не засоряет чат: показ в группе видит только написавший
- Вы решаете, что пускать: темы, ручное одобрение заказов

<a href="https://t.me/mgram?start=add_token-gh_p_ru">Подключить бота →</a>

### Для разработчиков

Подключите монетизацию к своему боту за пару строк — модуль [mgram-sdk](https://github.com/mgram-web/mgram-sdk):

```python
gate = MgramGate(AsyncMgram(MGRAM_API_KEY))
gate.setup(dp)               # задания спонсоров перед ответом бота
await gate.show_ad(message)  # показ рекламы после полезного ответа
```

| | |
|---|---|
| Python | `pip install mgram-sdk` &nbsp;·&nbsp; [PyPI](https://pypi.org/project/mgram-sdk/) &nbsp;·&nbsp; [код](https://github.com/mgram-web/mgram-sdk) |
| JavaScript / TypeScript | `npm i mgram-sdk` &nbsp;·&nbsp; [npm](https://www.npmjs.com/package/mgram-sdk) &nbsp;·&nbsp; [код](https://github.com/mgram-web/mgram-js) |
| Go | `go get github.com/mgram-web/mgram-go` &nbsp;·&nbsp; [pkg.go.dev](https://pkg.go.dev/github.com/mgram-web/mgram-go) |
| ИИ-ассистенты | `https://mcp.mgram.biz/mcp` &nbsp;·&nbsp; [MCP-сервер](https://github.com/mgram-web/mgram-mcp) |

| Язык | Шаблон бота |
|---|---|
| Русский | [monetizaciya-telegram-bota](https://github.com/mgram-web/monetizaciya-telegram-bota) |
| English | [telegram-bot-monetization](https://github.com/mgram-web/telegram-bot-monetization) |
| Español | [monetizar-bot-telegram](https://github.com/mgram-web/monetizar-bot-telegram) |
| Português | [ganhar-dinheiro-bot-telegram](https://github.com/mgram-web/ganhar-dinheiro-bot-telegram) |
| Bahasa Indonesia | [monetisasi-bot-telegram](https://github.com/mgram-web/monetisasi-bot-telegram) |
| Türkçe | [telegram-bot-para-kazanma](https://github.com/mgram-web/telegram-bot-para-kazanma) |

[API](https://api.mgram.biz/?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=dev) &nbsp;·&nbsp; [OpenAPI](https://mgram.biz/openapi.json) &nbsp;·&nbsp; [Примеры на Node.js](https://mgram.biz/en/developers?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=dev) &nbsp;·&nbsp; [Статья об API](https://mgram.biz/blog/api-monetizacii-telegram-bota?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=apiguide)

---

<p align="center"><b>1 500+</b> подключённых ботов &nbsp;·&nbsp; <b>27,7 млн</b> доставленных писем &nbsp;·&nbsp; <b>590 тыс.</b> показов рекламы &nbsp;·&nbsp; <b>650 тыс. ₽</b> начислено владельцам</p>

<p align="center"><sub>Данные на декабрь 2026 · живые цифры — на <a href="https://mgram.biz/?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=stats">mgram.biz</a> &nbsp;·&nbsp; <a href="mailto:support@mgram.biz">support@mgram.biz</a></sub></p>
