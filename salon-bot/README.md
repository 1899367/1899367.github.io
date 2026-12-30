# AI booking assistant for a beauty studio (n8n + Telegram)

**[See it in the portfolio](https://1899367.github.io/#salon)** · [workflow.json](workflow.json)

A Telegram bot that answers questions about services and prices, collects a booking request in an ordinary chat and alerts the owner. This is a demo: the studio, its prices and its address are made up.

<p>
<img src="../img/s_price_en.jpg" alt="The bot gives prices" width="30%">
<img src="../img/s_book_en.jpg" alt="The bot takes a booking request" width="30%">
<img src="../img/s_own_en.jpg" alt="The owner gets an alert" width="30%">
</p>

The screens are drawn from the bot's real replies. Names and phone numbers are made up.

## How it works

1. A client writes to the bot in Telegram.
2. The workflow sorts the message: `/start`, text, or anything else such as a voice note.
3. The AI answers from the price list and remembers the conversation.
4. When the client confirms the details, the request is saved to a table.
5. The owner gets a Telegram message with the service, time, name and phone.

If the AI fails, the client gets a short apology instead of silence.

## Run it yourself

1. Import `workflow.json` into n8n.
2. Add your Telegram bot token and Google Gemini API key as credentials.
3. Create a data table named `Salon bookings` with text columns: `client_name`, `phone`, `service`, `preferred_time`, `telegram_username`, `chat_id`, `status`.
4. In the `Alert Owner` node, replace `OWNER_CHAT_ID` with the owner's chat ID.
5. Publish the workflow.

The file contains no keys, tokens or personal IDs. The Gemini node can be swapped for Claude or another model.

## Limits

- The bot does not see a calendar, so a person confirms the slot.
- On the free Gemini plan a reply took from 1 to 20 seconds in tests.
- For real clients, use a paid AI plan: on the free one Google may use the messages to improve its products.

## По-русски

Telegram-бот для вымышленной студии красоты: отвечает по прайсу, принимает заявку в переписке, сохраняет её в таблицу и сообщает владельцу. Время подтверждает человек, календаря бот не видит. Чтобы запустить, импортируйте `workflow.json` в n8n, добавьте свои ключи, создайте таблицу `Salon bookings` и укажите чат владельца.

Idea, requirements and testing: Tatyana. Built with Claude.

© 2026 Татьяна. Все права защищены.
