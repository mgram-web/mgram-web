<p align="center">**Русский** · [English](https://github.com/mgram-web/mgram-web/blob/main/docs/README.en.md)</p>

<p align="center">
  <a href="https://mgram.biz/?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=banner"><img src="assets/banner.png" alt="MGRAM" width="100%"></a>
</p>

<p align="center">
  <a href="https://mgram.biz/?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=badge"><img alt="mgram.biz" src="https://img.shields.io/badge/mgram.biz-f2c94c?style=for-the-badge&labelColor=111111"></a>
  <a href="https://t.me/mgram?start=gh_p_ru_badge"><img alt="@mgram" src="https://img.shields.io/badge/@mgram-f2c94c?style=for-the-badge&labelColor=111111&logo=telegram&logoColor=white"></a>
  <a href="https://t.me/mgram_channel"><img alt="@mgram_channel" src="https://img.shields.io/badge/@mgram__channel-f2c94c?style=for-the-badge&labelColor=111111&logo=telegram&logoColor=white"></a>
  <a href="https://api.mgram.biz/?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=badge"><img alt="API" src="https://img.shields.io/badge/API-api.mgram.biz-f2c94c?style=for-the-badge&labelColor=111111"></a>
</p>

## Привет! Мы — MGRAM 👋

**Рекламная сеть внутри Telegram.** Соединяем рекламодателей с аудиторией Telegram-ботов, групп и каналов: рекламодатели платят только за результат, владельцы площадок получают **70% от каждого размещения**.

<table>
<tr>
<td width="50%" valign="top">

### 📣 Рекламодателям

- **Рассылки** — пост приходит обычным сообщением от бота, которым человек уже пользуется
- **Показы** — короткая реклама сразу после ответа бота или сообщения в группе
- **Строка в каналах** — ваша ссылка в конце постов подключённых каналов
- **Подписчики и запуски** — живые люди в канал, бота или Mini App, оплата за подтверждённое действие
- Фильтры: тематики, страны и регионы, язык, Premium

**[Запустить рекламу →](https://t.me/mgram?start=gh_p_ru_adv)**

</td>
<td width="50%" valign="top">

### 💰 Владельцам ботов, групп и каналов

- **70%** от каждой рекламы в боте или группе, **60%** — в канале
- Обязательная подписка работает **с первого пользователя**
- Реклама не засоряет чат: показ в группе видит только написавший
- Вы решаете, что пускать: темы, ручное одобрение заказов
- Вывод в USDT, без документов

**[Подключить бота →](https://t.me/mgram?start=add_token-gh_p_ru)**

</td>
</tr>
</table>

## 🧑‍💻 Для разработчиков

Подключите монетизацию к своему боту за пару строк — модуль [**mgram-sdk**](https://github.com/mgram-web/mgram-sdk):

```python
from mgram_sdk import AsyncMgram
from mgram_sdk.aiogram import MgramGate

gate = MgramGate(AsyncMgram(MGRAM_API_KEY))
gate.setup(dp)               # задания спонсоров перед ответом бота
await gate.show_ad(message)  # показ рекламы после полезного ответа
```

| | |
|---|---|
| 📦 **[mgram-sdk](https://github.com/mgram-web/mgram-sdk)** | Python-модуль: aiogram 3, python-telegram-bot, вебхуки, синхронный и асинхронный клиент |
| 🧪 **[telegram-bot-monetization](https://github.com/mgram-web/telegram-bot-monetization)** | Готовые примеры монетизации ботов |
| 📚 **[API](https://api.mgram.biz/?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=dev)** | 29 методов: задания, показы, статистика, вебхуки, Partner API для конструкторов ботов |
| 🧾 **[OpenAPI](https://mgram.biz/openapi.json)** | Описание API для генераторов кода и ИИ-ассистентов |
| 🌍 **[Примеры на Node.js](https://mgram.biz/en/developers?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=dev)** | grammY, Telegraf, Mini App |

## 🌍 Шаблоны ботов на 6 языках

| Язык | Репозиторий | Что внутри |
|---|---|---|
| 🇷🇺 Русский | [monetizaciya-telegram-bota](https://github.com/mgram-web/monetizaciya-telegram-bota) | шаблон бота aiogram 3, обязательная подписка, показы, тесты |
| 🇬🇧 English | [telegram-bot-monetization](https://github.com/mgram-web/telegram-bot-monetization) | шаблон бота aiogram 3, обязательная подписка, показы, тесты |
| 🇪🇸 Español | [monetizar-bot-telegram](https://github.com/mgram-web/monetizar-bot-telegram) | шаблон бота aiogram 3, обязательная подписка, показы, тесты |
| 🇧🇷 Português | [ganhar-dinheiro-bot-telegram](https://github.com/mgram-web/ganhar-dinheiro-bot-telegram) | шаблон бота aiogram 3, обязательная подписка, показы, тесты |
| 🇮🇩 Bahasa Indonesia | [monetisasi-bot-telegram](https://github.com/mgram-web/monetisasi-bot-telegram) | шаблон бота aiogram 3, обязательная подписка, показы, тесты |
| 🇹🇷 Türkçe | [telegram-bot-para-kazanma](https://github.com/mgram-web/telegram-bot-para-kazanma) | шаблон бота aiogram 3, обязательная подписка, показы, тесты |

## 📊 MGRAM в цифрах

<table>
<tr>
<td align="center"><h3>1 500+</h3>подключённых ботов</td>
<td align="center"><h3>27,7 млн</h3>доставленных писем</td>
<td align="center"><h3>590 тыс.</h3>показов рекламы</td>
<td align="center"><h3>650 тыс. ₽</h3>начислено владельцам</td>
</tr>
</table>

<sub>Данные на декабрь 2026 · живые цифры — на <a href="https://mgram.biz/?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=stats">mgram.biz</a></sub>

## 🔗 Ссылки

✉️ [support@mgram.biz](mailto:support@mgram.biz) · [Сайт](https://mgram.biz/?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=links) · [Бот @mgram](https://t.me/mgram?start=gh_p_ru_links) · [Новости](https://t.me/mgram_channel) · [Чат](https://t.me/mgram_chat) · [Цены](https://mgram.biz/ceny-na-reklamu-v-telegram-botah?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=links) · [База знаний](https://mgram.biz/docs?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=links) · [Каталог ботов](https://mgram.biz/catalog?utm_source=github&utm_medium=mgram-web&utm_campaign=ru&utm_content=links)
