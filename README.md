# TattooTime — VK-бот тату-студии

Демонстрационный чат-бот ВКонтакте на Python и [VKBottle](https://vkbottle.readthedocs.io/ru/latest/).
Бот работает в личных сообщениях сообщества и показывает каталог услуг студии,
прайс-лист и ссылку для связи с менеджером.

## Возможности

- `/start` или первое сообщение — приветствие и главное меню.
- «Услуги» — список из 6 направлений, каждая услуга отдельной кнопкой.
- Страница услуги — описание и ориентировочная стоимость.
- «Прайс-лист» — компактный список цен с пояснением и переходом к услуге.
- «Связаться с менеджером» — ссылка из `CONTACT_URL` или понятное сообщение,
  если ссылка не настроена.
- Навигация построена на `payload` кнопок, главное меню доступно из любого раздела.
- Некорректные и неизвестные payload обрабатываются без падения бота.

## Структура проекта

```text
open_vk_bot_new/
├── main.py                     # точка входа, запуск polling
├── config.py                   # конфигурация из .env
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
├── pytest.ini
├── bot/
│   ├── labeler.py              # общий BotLabeler
│   ├── payloads.py             # команды и разбор payload
│   ├── catalog_provider.py     # ленивая загрузка каталога
│   ├── handlers/               # обработчики разделов
│   │   ├── start.py
│   │   ├── services.py
│   │   ├── price.py
│   │   ├── contacts.py
│   │   └── menu.py             # меню и fallback
│   ├── keyboards/              # сборка клавиатур
│   │   ├── main_menu.py
│   │   ├── services_menu.py
│   │   └── navigation.py
│   └── services/
│       ├── catalog.py          # модели и загрузка JSON
│       └── texts.py            # тексты сообщений
├── data/
│   ├── studio.json             # информация о студии
│   └── services.json           # каталог услуг
└── tests/
    ├── test_catalog.py
    └── test_navigation.py
```

## Установка

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Windows CMD:

```cmd
.venv\Scripts\activate.bat
```

Установка зависимостей:

```bash
pip install -r requirements.txt
```

## Настройка `.env`

Скопируйте `.env.example` в `.env` и заполните значения:

```env
VK_TOKEN=your_community_token
COMMUNITY_ID=123456789
OWNER_ID=987654321
CONTACT_URL=https://vk.me/ink_room
```

| Переменная | Назначение |
|---|---|
| `VK_TOKEN` | Токен сообщества ВКонтакте |
| `COMMUNITY_ID` | ID сообщества |
| `OWNER_ID` | ID владельца проекта |
| `CONTACT_URL` | Ссылка для связи с менеджером |

Файл `.env` добавлен в `.gitignore` и не должен попадать в репозиторий.

## Запуск

```bash
python main.py
```

Если `VK_TOKEN` не задан или JSON-данные некорректны, бот выведет понятную
ошибку и завершится, не подключаясь к VK.

## Проверка в сообществе ВКонтакте

1. Создайте сообщество или откройте существующее.
2. Включите сообщения сообщества: «Управление» → «Сообщения».
3. Создайте токен с правами на сообщения и управление сообществом.
4. Укажите токен в `.env` (`VK_TOKEN`) и запустите `python main.py`.
5. Напишите сообществу в личные сообщения и отправьте `/start`.

## Тесты

```bash
pytest
```

Тесты не подключаются к VK и не используют реальный токен — проверяются
загрузка JSON, каталог, цены, payload и клавиатуры навигации, а также
обработка отсутствующего `CONTACT_URL`.
