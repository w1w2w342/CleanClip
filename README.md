# CleanClip

Мобильное приложение для Android и локальный веб-клиент для скачивания, обрезки, очистки метаданных и отложенной автопубликации вертикальных роликов (9:16, 60 FPS) в TikTok Studio — без хранения email и паролей.

> **Важно:** репозиторий подготовлен без личных данных. Вход в TikTok выполняется один раз на самом устройстве через официальное окно авторизации; сессия (cookies) хранится исключительно локально в Android `CookieManager` и не выгружается в облачные бэкапы (`android:allowBackup="false"`).

## Возможности

- **Загрузка и подготовка видео**
  - Скачивание роликов по ссылке (TikTok напрямую, Shorts/Reels через локальный сервер `yt-dlp`).
  - Встроенный редактор обрезки (trimmer), очистка EXIF/метаданных и экспорт в галерею (`Movies/CleanClip`).
  - Шаблоны хэштегов (добавление, применение одним тапом, удаление).
- **Публикация и расписание**
  - Прямая публикация в TikTok Studio из приложения (`Сейчас`) с чистым именем загружаемого файла (`clip.mp4`), чтобы в описание не подставлялись лишние слова.
  - Отложенный автопостинг в фоне (`Расписание`) с точными будильниками Android, пакетным добавлением роликов и авторасстановкой по пиковым часам.
  - Автоматическое удаление опубликованного видео из очереди расписания (и временного файла) с сохранением записи в истории.
- **Статистика**
  - Подробная аналитика аккаунта TikTok напрямую по `@username` или ссылке на профиль: подписчики, просмотры, лайки, комментарии, репосты, сохранения, средние показатели, ER% и разбор по последним роликам.
  - Тепловая карта лучших часов публикации (Heatmap) и компактная история публикаций с кнопками **«Скрыть»** и **«Очистить»**.
- **Безопасность и приватность**
  - **Zero-Credentials Auth:** CleanClip не запрашивает, не шифрует и не сохраняет email или пароль TikTok.
  - Вход в приложение по защите: **Лицо** (CleanID / BiometricPrompt), **Палец** (отпечаток) или **Пароль** (4-значный PIN).
  - `android:allowBackup="false"` в `AndroidManifest.xml`.
- **Интерфейс**
  - Светлая и тёмная темы, стеклянная нижняя навигация и плавное переключение вкладок.

## Структура проекта

```text
CleanClip/
├── android/               # Нативное Android-приложение (Java, WebView, Foreground Service)
│   ├── AndroidManifest.xml
│   ├── res/
│   └── src/com/cleanclip/app/
│       ├── MainActivity.java
│       ├── MediaProcessor.java
│       ├── TikTokPublisher.java
│       ├── TikTokStatsFetcher.java
│       ├── ScheduleStore.java
│       ├── ScheduleAlarmManager.java
│       ├── ScheduleAlarmReceiver.java
│       ├── ScheduledPublishService.java
│       └── ClipFileProvider.java
├── public/                # UI (HTML/CSS/JS), упаковываемый в APK и раздаваемый сервером
├── server.js              # Необязательный локальный ПК-сервер (yt-dlp + FFmpeg)
├── build-apk.ps1          # Скрипт сборки и подписи CleanClip.apk (Windows)
├── settings.example.json  # Пример пустого конфига настроек
└── .gitignore
```

## Сборка APK (Windows)

Требуются JDK 21, Android SDK (`platforms/android-34`, `build-tools/35.0.0`) и debug keystore (`~/.android/debug.keystore`).

```powershell
powershell -ExecutionPolicy Bypass -File .\build-apk.ps1
```

Готовый файл появится в корне проекта как `CleanClip.apk`.

## Локальный сервер (опционально)

Для загрузки Reels/Shorts и обработки через FFmpeg на ПК:

```bash
node server.js
```

При первом запуске `server.js` автоматически создаст папку `data/` и пустой файл `data/settings.json` (без личных данных). Пример структуры — в `settings.example.json`.

## Приватность

- Файлы `data/`, `downloads/`, `android/build/`, `*.idsig`, `*.keystore`, `.env` исключены через `.gitignore`.
- Сессия TikTok хранится только локально на устройстве пользователя.
- Используйте приложение ответственно и с соблюдением правил платформы TikTok.
