---
title: Aya assistant bot — политика конфиденциальности
---

# Политика конфиденциальности

Aya assistant bot (Ая) — личный Telegram-бот для небольшого круга людей, доступ выдаёт владелец бота.

## Какие данные Google получает бот

Только если пользователь сам подключил аккаунт Google и только в пределах прав, которые он подтвердил на экране Google:

- **Календарь** — просмотр, создание и изменение событий;
- **Google Диск, Документы, Таблицы** — поиск, чтение, создание и изменение файлов;
- **Gmail** — поиск и чтение писем, черновики, отправка писем.

## Как они используются

- Только чтобы выполнить запрос пользователя в чате с ботом: показать встречи, записать строку в таблицу, найти письмо и т. п.
- Необратимые действия — отправка письма, удаление или перезапись файла — выполняются только после явного подтверждения пользователя.
- Для понимания запроса бот использует языковую модель Claude (Anthropic, API). Фрагменты данных Google, нужные для ответа, передаются модели вместе с запросом. По условиям API они не используются для обучения моделей.
- Данные не продаются, не используются для рекламы и не передаются третьим лицам, кроме описанного выше.
- Использование данных, полученных через API Google, соответствует [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), включая требования Limited Use.

## Где и как хранятся

- Ключ доступа к Google (refresh token) хранится в зашифрованной базе данных на сервере бота. Модели и истории переписки он не передаётся.
- Содержимое писем и файлов бот отдельно не хранит. Фрагменты, которые попали в ответ бота, остаются в истории переписки с ботом на том же сервере.

## Как отключить и удалить

- Команда отключения Google в самом боте — ключ доступа удаляется из базы.
- Или в настройках аккаунта Google: [myaccount.google.com/permissions](https://myaccount.google.com/permissions) — отозвать доступ приложения.
- Чтобы удалить историю переписки, напишите владельцу бота.

---

## English

**What Google data the bot accesses.** Only after the user connects their Google account, and only within the permissions they approve on Google's consent screen: Calendar (view, create, edit events); Drive, Docs and Sheets (search, read, create and edit files); Gmail (search and read messages, drafts, sending).

**How it is used.** Only to carry out the user's own requests in the chat with the bot. Irreversible actions (sending an email, deleting or overwriting a file) require the user's explicit confirmation. To understand requests the bot uses the Claude language model via the Anthropic API; the parts of Google data needed for a reply are sent to the model with the request and, under the API terms, are not used for model training. Data is not sold, not used for advertising and not shared with other third parties. The use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

**Storage.** The Google refresh token is stored in an encrypted database on the bot's server and is never shown to the model or written to chat history. Email and file contents are not stored separately; fragments that appear in the bot's replies remain in the chat history on the same server.

**Revoking access.** Use the disconnect command in the bot (the token is deleted), or revoke access at [myaccount.google.com/permissions](https://myaccount.google.com/permissions). To delete chat history, contact the bot owner.
