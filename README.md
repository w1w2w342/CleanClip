# CleanClip

Мобильное приложение для Android и локальный веб-клиент для скачивания, обрезки, очистки метаданных и отложенной автопубликации вертикальных роликов (9:16, 60 FPS) в TikTok Studio — без хранения email и паролей.

> **Важно:** репозиторий подготовлен без личных данных. Вход в TikTok выполняется один раз на самом устройстве через официальное окно авторизации; сессия (cookies) хранится исключительно локально в Android `CookieManager` и не выгружается в облачные бэкапы (`android:allowBackup="false"`).

## Скриншоты (30 экранов)

### Обработка видео (светлая тема)

| Главный экран | Настройки и экспорт | Режим 30 FPS |
| :---: | :---: | :---: |
| <img src="screenshots/01-light-processing-top.png" width="240" alt="Обработка — главный экран" /> | <img src="screenshots/02-light-processing-controls.png" width="240" alt="Обработка — настройки и экспорт" /> | <img src="screenshots/03-light-processing-30fps.png" width="240" alt="Обработка — режим 30 FPS" /> |

### Публикация и шаблоны хэштегов

| Сейчас | Описание и хэштеги | Новый шаблон |
| :---: | :---: | :---: |
| <img src="screenshots/04-light-publish-now-top.png" width="240" alt="Публикация — Сейчас" /> | <img src="screenshots/05-light-publish-now-tags.png" width="240" alt="Описание и шаблоны хэштегов" /> | <img src="screenshots/06-light-publish-new-template.png" width="240" alt="Добавление нового шаблона" /> |

### Расписание и шторки

| Время выкладывать | Очередь публикаций | Выбор интервала |
| :---: | :---: | :---: |
| <img src="screenshots/07-light-schedule-top.png" width="240" alt="Расписание — верх" /> | <img src="screenshots/08-light-schedule-queue.png" width="240" alt="Расписание — очередь" /> | <img src="screenshots/09-light-schedule-interval.png" width="240" alt="Выбор интервала" /> |

| Дата и время | Загрузка пачки | Процесс публикации |
| :---: | :---: | :---: |
| <img src="screenshots/10-light-schedule-datetime.png" width="240" alt="Выбор даты и времени" /> | <img src="screenshots/11-light-schedule-batch.png" width="240" alt="Загрузка пачки видео" /> | <img src="screenshots/21-light-publish-sheet.png" width="240" alt="Шторка публикации в TikTok Studio" /> |

### Подробная статистика TikTok

| Профиль и KPI | Подробно по роликам | Heatmap и история |
| :---: | :---: | :---: |
| <img src="screenshots/12-light-stats-top.png" width="240" alt="Статистика — KPI и ER%" /> | <img src="screenshots/13-light-stats-videos.png" width="240" alt="Статистика по роликам" /> | <img src="screenshots/14-light-stats-heatmap.png" width="240" alt="Heatmap и история публикаций" /> |

### Настройки и защита (Лицо / Палец / Пароль)

| Настройки — Лицо | Настройки — Палец | Настройки — Пароль |
| :---: | :---: | :---: |
| <img src="screenshots/15-light-settings-face.png" width="240" alt="Настройки — режим Лицо" /> | <img src="screenshots/16-light-settings-finger.png" width="240" alt="Настройки — режим Палец" /> | <img src="screenshots/17-light-settings-pin.png" width="240" alt="Настройки — режим Пароль" /> |

| Вход — CleanID (Лицо) | Вход — Отпечаток | Вход — Пароль (PIN) |
| :---: | :---: | :---: |
| <img src="screenshots/18-light-lock-face.png" width="240" alt="Экран входа CleanID" /> | <img src="screenshots/19-light-lock-finger.png" width="240" alt="Экран входа по отпечатку" /> | <img src="screenshots/20-light-lock-pin.png" width="240" alt="Экран входа по паролю" /> |

### Тёмная тема

| Обработка | Публикация — Сейчас | Расписание |
| :---: | :---: | :---: |
| <img src="screenshots/22-dark-processing.png" width="240" alt="Тёмная тема — Обработка" /> | <img src="screenshots/23-dark-publish-now.png" width="240" alt="Тёмная тема — Сейчас" /> | <img src="screenshots/24-dark-schedule.png" width="240" alt="Тёмная тема — Расписание" /> |

| Дата и время | Статистика — KPI | Heatmap и история |
| :---: | :---: | :---: |
| <img src="screenshots/25-dark-schedule-datetime.png" width="240" alt="Тёмная тема — дата и время" /> | <img src="screenshots/26-dark-stats-top.png" width="240" alt="Тёмная тема — Статистика" /> | <img src="screenshots/27-dark-stats-heatmap.png" width="240" alt="Тёмная тема — Heatmap" /> |

| Настройки — Лицо | Настройки — Пароль | Вход — CleanID |
| :---: | :---: | :---: |
| <img src="screenshots/28-dark-settings-face.png" width="240" alt="Тёмная тема — Настройки (Лицо)" /> | <img src="screenshots/29-dark-settings-pin.png" width="240" alt="Тёмная тема — Настройки (Пароль)" /> | <img src="screenshots/30-dark-lock-face.png" width="240" alt="Тёмная тема — CleanID" /> |

*(Для демонстрации экрана статистики использованы обезличенные демо-данные `@cleanclip_demo`.)*

## Возможности

- **Загрузка и подготовка видео:** скачивание роликов по ссылке (TikTok напрямую, Shorts/Reels через локальный `yt-dlp`), встроенный trimmer, очистка EXIF/метаданных, экспорт в галерею (`Movies/CleanClip`), шаблоны хэштегов.
- **Публикация и расписание:** прямая выкладка в TikTok Studio (`Сейчас`) с чистым именем файла (`clip.mp4`), фоновый автопостинг (`Расписание`) с точными будильниками Android, пакетной загрузкой и автоудалением опубликованных роликов из очереди.
- **Статистика:** подписчики, просмотры, лайки, комментарии, репосты, сохранения, средние показатели, ER%, разбор последних роликов, Heatmap лучших часов и управление историей (**Скрыть** / **Очистить**).
- **Безопасность и приватность (Zero-Credentials Auth):** CleanClip не запрашивает, не шифрует и не хранит email или пароль TikTok; вход выполняется один раз локально на устройстве (`android:allowBackup="false"`).
- **Защита входа в приложение:** **Лицо** (CleanID), **Палец** или **Пароль** (4-значный PIN).

## Сборка APK (Windows)

```powershell
powershell -ExecutionPolicy Bypass -File .\build-apk.ps1
```

## Локальный сервер (опционально)

```bash
node server.js
```

При первом запуске `server.js` автоматически создаст папку `data/` и пустой файл `data/settings.json`. Пример — в `settings.example.json`.

## Установка

Скачайте **`CleanClip.apk`** из раздела [Releases → Версия 1.0](https://github.com/w1w2w342/CleanClip/releases/tag/v1.0.0).
