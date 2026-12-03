# Twitch Thumbnails Downloader

A small Python utility that downloads and refreshes thumbnail images for recent archived Twitch broadcasts (VODs) belonging to selected channels.

It uses the Twitch Helix Videos API with `type=archive`, so it processes completed broadcasts only and excludes highlights and uploaded videos. The thumbnail URL is expanded to a 1920×1080 request, and JPG files are saved in per-channel folders.

[Русская документация](README.ru.md)

## Features

- Fetch only archived broadcast (VOD) metadata through the Twitch Helix API using `type=archive`.
- Exclude Twitch highlights and uploaded videos.
- Download thumbnails for multiple configured Twitch channels.
- Configure the number of latest videos to process (`max_videos`, up to 14 in the current configuration).
- Store thumbnails in a separate directory for each channel.
- Include the local creation date, VOD ID, channel name, and channel ID in generated filenames.
- Apply a configurable UTC offset when creating date-based filenames.
- Check the remote `Last-Modified` header when deciding whether an existing thumbnail should be refreshed.
- Write timestamped logs.

## Requirements

- Python 3.10 or newer is recommended.
- A Twitch application Client ID and Client Secret.
- Python package `requests`.

Install the dependency:

```powershell
py -m pip install requests
```

## Configuration

Edit `config.py`:

- `client_id` and `client_secret` — credentials from the [Twitch Developer Console](https://dev.twitch.tv/console/apps/).
- `folder_path` — root directory for downloaded thumbnails.
- `user_ids` — numeric Twitch user IDs to process.
- `max_videos` — number of recent videos to request (the current configuration documents a maximum of 14).
- `utc_offset_hours` — local time offset used in generated filenames.
- `log_folder` — log directory.

Example:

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

To find a numeric user ID from a Twitch login, run the helper:

```powershell
py get_twitch_user_id.py
```

The helper asks for a channel login and uses the configured Twitch application credentials to look up its ID.

## Run

```powershell
py twitch_thumbnails_downloader.py
```

The program processes the configured channels in order and pauses briefly between them to avoid sending requests too quickly.

## Output layout

The output is organized by channel:

```text
thumbnails/
├── channel_one/
│   └── YYYY-MM-DD - VOD_ID - thumbnail - channel_one - USER_ID.jpg
└── channel_two/
    └── YYYY-MM-DD - VOD_ID - thumbnail - channel_two - USER_ID.jpg
```

## Notes

- This project downloads VOD thumbnail images, not the VOD video files themselves.
- The configured Twitch IDs must belong to the channels whose thumbnails you want to collect.
- Keep Client ID and Client Secret private.
- Use downloaded images in accordance with Twitch's terms and the rights of their owners.