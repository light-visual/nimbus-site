# Light Visual

Лаунчер и клиент для Minecraft 1.21.11 на Fabric: аккаунт с любого ПК, каталог Modrinth, скины, друзья и голосовые звонки, HUD, 31 модуль, View Model и фиолетовое облачное небо.

- Сайт: https://light-visual.github.io/nimbus-site/
- Скачать: https://github.com/light-visual/nimbus-site/releases/latest
- Сервер аккаунтов: https://light-visual-auth.netlify.app

## Возможности

- **Аккаунт** — вход с любого ПК, UUID, смена сервера аккаунтов.
- **Скины** — 8 встроенных вариантов и свой PNG 64×64, модели Classic и Slim. Скин применяется в игре без перезапуска и синхронизируется с друзьями.
- **Друзья** — поиск по нику, заявки, чат с непрочитанными, статус «в сети» и голосовые WebRTC-звонки прямо из лаунчера.
- **Клиент** — меню на Right Shift, HUD «Премиум», 31 модуль, View Model, фиолетовое облачное небо, ванильный шрифт Minecraft, изумрудная плетёная шляпа.
- **Modrinth** — каталог модов, ресурспаков и шейдеров с установкой в один клик.
- **Сборка** — автоматическая установка Minecraft и Fabric, выбор версии и папок модов.

## Загрузки 1.3.26

| Файл | Размер | SHA256 |
| --- | --- | --- |
| [Установщик](https://github.com/light-visual/nimbus-site/releases/download/v1.3.26/LightVisualLauncher-Setup-1.3.26.exe) | 91,0 МБ | `1F17BF1575D3FF9DD08066F2ACEE0F5C6D7F4738B76F4FC8EBC8E288E3935219` |
| [Portable ZIP](https://github.com/light-visual/nimbus-site/releases/download/v1.3.26/LightVisualLauncher-1.3.26-win32-x64.zip) | 123,2 МБ | `14A95C5E8AAF1F66FBAA5790C614E778ED63E7E87A07C789E1FD6C3631C4D572` |
| [Установщик ZIP](https://github.com/light-visual/nimbus-site/releases/download/v1.3.26/LightVisualLauncher-Setup-1.3.26.zip) | 91,0 МБ | `415D236877A74EE78E1DBEE284315BC1E22A4D91B3B47A413624467BD791C2F8` |
| [Клиент 2.0.23](downloads/light-visual-1.21.11-2.0.23.jar) | 365 КБ | `12A59B0EFA004385CA5008E448E5D157B9CF9CA000FF079EE6570B2E214E9BE6` |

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
