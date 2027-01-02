# Light Visual

Лаунчер и клиент для Minecraft 1.21.11 на Fabric: аккаунт с любого ПК, каталог Modrinth, скины, друзья и голосовые звонки, меню на Right Shift по структуре HappyVisual с темой Light Visual, 31 родной модуль, View Model и фиолетовое облачное небо.

- Сайт: https://light-visual.github.io/nimbus-site/
- Скачать: https://github.com/light-visual/nimbus-site/releases/latest
- Сервер аккаунтов: https://light-visual-auth.netlify.app

## Возможности

- **Аккаунт** — вход с любого ПК, UUID, смена сервера аккаунтов.
- **Скины** — 8 встроенных вариантов и свой PNG 64×64, модели Classic и Slim. Скин применяется в игре без перезапуска и синхронизируется с друзьями.
- **Друзья** — поиск по нику, заявки, чат с непрочитанными, статус «в сети» и голосовые WebRTC-звонки прямо из лаунчера.
- **Клиент** — меню на Right Shift, HUD «Премиум», 31 родной модуль, Target HUD с лицом цели, View Model, фиолетовое облачное небо, ванильный шрифт Minecraft, изумрудная плетёная шляпа.
- **Modrinth** — каталог модов, ресурспаков и шейдеров с установкой в один клик.
- **Сборка** — автоматическая установка Minecraft и Fabric, выбор версии и папок модов.

## Загрузки 1.3.31

| Файл | Размер | SHA256 |
| --- | --- | --- |
| [Установщик](https://github.com/light-visual/nimbus-site/releases/download/v1.3.31/LightVisualLauncher-Setup-1.3.31.exe) | 92,2 МБ | `F7890F9C2E729042F0D465E61316C82F9BA4C33D639B067D0F23DAA0DD718257` |
| [Portable ZIP](https://github.com/light-visual/nimbus-site/releases/download/v1.3.31/LightVisualLauncher-1.3.31-win32-x64.zip) | 124,2 МБ | `E178B32724605A00CF1ECFC3E95CB4059DF7281E76D27D98096B4B7EC5F0F6B2` |
| [Установщик ZIP](https://github.com/light-visual/nimbus-site/releases/download/v1.3.31/LightVisualLauncher-Setup-1.3.31.zip) | 92,2 МБ | `6415B4C4588CFA4F56DBA25CC75E02CC1B9A609260D8711F1C520CC4AA691875` |
| [Клиент 2.0.26](downloads/light-visual-1.21.11-2.0.26.jar) | 1,4 МБ | `3F5AD31344B5DEF24CE6828BD538443DB7B5C24E03C2C95196FCD75F8919A9F3` |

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
