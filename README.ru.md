# Twitch Thumbnails Downloader

Небольшая Python-программа для скачивания и обновления обложек последних завершённых трансляций (VOD) выбранных каналов Twitch.

Программа обращается к Twitch Helix Videos API с параметром `type=archive`: обрабатываются только архивные трансляции, без Highlights и загруженных вручную видео. JPG-файлы сохраняются в отдельных папках стримеров.

[English documentation](README.md)

## Возможности

- Получение только архивных трансляций (VOD) через Twitch Helix API с параметром `type=archive`.
- Исключение Highlights и видео, загруженных вручную.
- Загрузка обложек нескольких каналов Twitch.
- Настройка количества последних видео через `max_videos` (в текущей конфигурации максимум — 14).
- Отдельная папка для каждого канала.
- Имена файлов с локальной датой, ID VOD, именем и ID канала.
- Настройка часового смещения UTC для формирования даты в имени файла.
- Проверка HTTP-заголовка `Last-Modified` при решении, нужно ли обновить уже существующую обложку.
- Логи с временными метками.

## Требования

- Рекомендуется Python 3.10 или новее.
- Twitch Client ID и Client Secret.
- Python-пакет `requests`.

Установка зависимости:

```powershell
py -m pip install requests
```

## Настройка

Откройте `config.py`:

- `client_id` и `client_secret` — данные приложения из [Twitch Developer Console](https://dev.twitch.tv/console/apps/).
- `folder_path` — корневая папка для обложек.
- `user_ids` — числовые ID каналов Twitch.
- `max_videos` — количество последних видео (текущая конфигурация рассчитана максимум на 14).
- `utc_offset_hours` — смещение часового пояса для дат в именах файлов.
- `log_folder` — папка логов.

Пример:

```python
client_id = "YOUR_TWITCH_CLIENT_ID"
client_secret = "YOUR_TWITCH_CLIENT_SECRET"

folder_path = "thumbnails"
user_ids = [
    "641972806",  # KaiCenat
    "99899949",   # bratishkinoff (BratishkinOFF)
]
max_videos = 14
utc_offset_hours = 3
log_folder = "logs/download_all_thumbnails"
```

Чтобы узнать числовой ID канала по его логину, запустите вспомогательный скрипт:

```powershell
py get_twitch_user_id.py
```

Он запросит логин канала и получит ID через Twitch API с использованием настроенных учётных данных приложения.

## Запуск

```powershell
py twitch_thumbnails_downloader.py
```

Программа последовательно обрабатывает настроенные каналы и делает небольшую паузу между ними, чтобы не отправлять запросы слишком часто.

## Структура результатов

```text
thumbnails/
├── channel_one/
│   └── YYYY-MM-DD - VOD_ID - thumbnail - channel_one - USER_ID.jpg
└── channel_two/
    └── YYYY-MM-DD - VOD_ID - thumbnail - channel_two - USER_ID.jpg
```

## Примечания

- Программа скачивает именно изображения обложек VOD, а не сами видео.
- Указывайте ID тех каналов, чьи обложки хотите собирать.
- Не публикуйте Client ID и Client Secret.
- Используйте изображения с соблюдением условий Twitch и прав их владельцев.