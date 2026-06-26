# WB Radar Bot — @SaidikWBBot

Telegram-бот для анализа Wildberries. Парсит товары по поисковому запросу, отдаёт Excel-отчёт с ценами, рейтингами и продавцами.

## Фичи
- Поиск товаров на WB по любому запросу
- Excel-отчёт: ID, Название, Бренд, Цена, Рейтинг, Отзывы, Продавец
- Оплата Telegram Stars (500⭐/мес)
- Бесплатный триал 3 дня
- Админ-панель: блокировка, продление, статистика
- Rate limit 4 сек (безопасный для WB)

## Стек
- **Python 3.14** + **aiogram 3.x**
- **cloudscraper** — обход Cloudflare WB
- **openpyxl** — генерация Excel
- **Telegram Stars API** — оплата

## Деплой
```bash
git clone https://github.com/Saidikcs/wb-radar-bot
cd wb-radar-bot
pip install -r requirements.txt
BOT_TOKEN="ваш_токен" python bot.py
```

## Контакты
- Telegram: @SaidikWBBot
- Разработчик: @Saidikcs
