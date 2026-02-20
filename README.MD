# Functional Telegram Bot (Python)

Telegram-бот с несколькими командами, меню-кнопками и реакциями на фразы.
У бота есть разделы Settings и Pictures, а также встроенная справка и “fun”-команда.

## Features
- Главное меню: `/start` → кнопки `/pictures` и `/settings`
- Settings меню: кнопки `Help`, `Fun (rickroll)`, `Back`
- Pictures меню: категории `Space`, `Nature`, `Ocean`, `Futuristic`
- Отправка нескольких картинок по выбранной категории
- Реакции на фразы: `Your name`, `Haha`, `Bye` и другие

## Tech Stack
- Python
- pyTelegramBotAPI (telebot)

## Setup
1) Установите библиотеку:
```bash
pip install pyTelegramBotAPI
Вставьте токен бота в код (BotFather):

token = "..."

⚠️ Не публикуйте токен в GitHub. Лучше хранить его в переменной окружения.

Подготовьте картинки рядом с файлом бота:

space1.jpg, space2.jpg, space3.jpg

nature1.jpg, nature2.jpg, nature3.jpg

ocean1.jpg, ocean2.jpg, ocean3.jpg

future1.jpg, future2.jpg, future3.jpg

Запустите:

python bot.py
Usage
/start — открыть главное меню

/pictures — выбрать категорию и получить картинки

/settings — открыть меню настроек (Help/Fun/Back)