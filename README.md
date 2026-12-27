# Light Visual

Лаунчер и клиент для Minecraft 1.21.11 на Fabric: аккаунт с любого ПК, каталог Modrinth, скины, друзья и голосовые звонки, HUD в стиле HappyVisual, меню на Right Shift как в HappyVisual, 118 модулей, View Model и фиолетовое облачное небо.

- Сайт: https://light-visual.github.io/nimbus-site/
- Скачать: https://github.com/light-visual/nimbus-site/releases/latest
- Сервер аккаунтов: https://light-visual-auth.netlify.app

## Возможности

- **Аккаунт** — вход с любого ПК, UUID, смена сервера аккаунтов.
- **Скины** — 8 встроенных вариантов и свой PNG 64×64, модели Classic и Slim. Скин применяется в игре без перезапуска и синхронизируется с друзьями.
- **Друзья** — поиск по нику, заявки, чат с непрочитанными, статус «в сети» и голосовые WebRTC-звонки прямо из лаунчера.
- **Клиент** — меню на Right Shift, HUD «Премиум» и Happy-HUD (броня, эффекты, остров, скорборд), 118 модулей, Target HUD с лицом цели, View Model, фиолетовое облачное небо, ванильный шрифт Minecraft, изумрудная плетёная шляпа.
- **Modrinth** — каталог модов, ресурспаков и шейдеров с установкой в один клик.
- **Сборка** — автоматическая установка Minecraft и Fabric, выбор версии и папок модов.

## Загрузки 1.3.27

| Файл | Размер | SHA256 |
| --- | --- | --- |
| [Установщик](https://github.com/light-visual/nimbus-site/releases/download/v1.3.27/LightVisualLauncher-Setup-1.3.27.exe) | 92,3 МБ | `D8F20A85D8BAEDE7BDF632205758FC13C5DA4DF72E400DF94E9D7FD64F8AE194` |
| [Portable ZIP](https://github.com/light-visual/nimbus-site/releases/download/v1.3.27/LightVisualLauncher-1.3.27-win32-x64.zip) | 124,4 МБ | `6C84DDBDA9821D61E565444909ABB664542A4147F17EC2984A9BAFA03B68A080` |
| [Установщик ZIP](https://github.com/light-visual/nimbus-site/releases/download/v1.3.27/LightVisualLauncher-Setup-1.3.27.zip) | 92,3 МБ | `0E95C74FD94C3BEED6637E0B9D65851E1B61938E45FB64E356682DC301A48781` |
| [Клиент 2.0.24](downloads/light-visual-1.21.11-2.0.24.jar) | 1,6 МБ | `DBA70A91613858801F86C6D552DF74994769FDCC90263FE62B892E8AF58CB46B` |

Все суммы также лежат в [`downloads/SHA256SUMS.txt`](downloads/SHA256SUMS.txt).

## Устройство репозитория

| Файл | Назначение |
| --- | --- |
| `index.html` | Главная: возможности, каталог, клиент, темы, загрузки, установка, FAQ, changelog |
| `account.html` | Вход и регистрация, профиль с UUID, смена сервера аккаунтов |
| `style.css` | Оформление сайта, адаптив до 360 px |
| `script.js` | Темы, мобильное меню, анимации появления, копирование SHA256 |
| `account.js` | Запросы к серверу аккаунтов, токен сессии, сервер в localStorage |
| `downloads/` | Jar клиента и `SHA256SUMS.txt`; установщик и ZIP — в Releases |
| `assets/` | Логотип и скриншоты лаунчера и установщика |

## Локальный просмотр

Из корня репозитория запусти любой статический сервер:

```
npx serve .
```

Открой `http://localhost:3000`. Открывать `index.html` напрямую через `file://` не стоит: личный кабинет делает fetch-запросы, а браузер блокирует их для локальных файлов.

## Публикация

Сайт — обычные HTML, CSS и JS, сборка не нужна. Он публикуется на GitHub Pages из ветки `main`, папка `/ (root)`.

Крупные файлы нельзя класть в репозиторий: GitHub отклоняет файлы больше 100 МБ, а portable ZIP весит 123 МБ. Поэтому установщик и архивы публикуются через Releases, а сайт и небольшие файлы (jar, суммы) лежат в репозитории.

## Обновление версии

1. Собери установщик и portable ZIP, загрузи их в новый Release с тегом `v<версия>`.
2. Положи новый jar клиента в `downloads/` и удали старый.
3. Пересчитай контрольные суммы:

```
Get-ChildItem downloads -File | Where-Object { $_.Name -ne 'SHA256SUMS.txt' } | ForEach-Object {
  "{0}  {1}" -f (Get-FileHash $_.FullName -Algorithm SHA256).Hash.ToUpper(), $_.Name
} | Set-Content downloads\SHA256SUMS.txt -Encoding ASCII
```

4. Обнови в `index.html` ссылки, версии, размеры и хэши в блоке `#download`, число модулей и changelog.

## Сервер аккаунтов

Личный кабинет и лаунчер обращаются к `https://light-visual-auth.netlify.app` (Netlify Functions + Blobs). Адрес можно изменить на странице `account.html` в блоке «Сервер аккаунтов» или параметром `?server=https://auth.example.com`.

Для публичного сайта нужен HTTPS-сервер: браузер блокирует запросы с `https://` на `http://` как mixed content. Исключение — локальная проверка на `http://127.0.0.1`.

## Контакты

Telegram: [@keyraft](https://t.me/keyraft)
