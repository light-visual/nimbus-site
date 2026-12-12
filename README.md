# Light Visual

Лаунчер и клиент для Minecraft 1.21.11 на Fabric: аккаунт с любого ПК, каталог Modrinth, скины, друзья и голосовые звонки, HUD и 30 модулей.

- Сайт: https://light-visual.github.io/nimbus-site/
- Скачать: https://github.com/light-visual/nimbus-site/releases/latest
- Сервер аккаунтов: https://light-visual-auth.netlify.app

## Возможности

- **Аккаунт** — вход с любого ПК, UUID, смена сервера аккаунтов.
- **Скины** — 8 встроенных вариантов и свой PNG 64×64, модели Classic и Slim. Скин применяется в игре без перезапуска и синхронизируется с друзьями.
- **Друзья** — поиск по нику, заявки, чат с непрочитанными, статус «в сети» и голосовые WebRTC-звонки прямо из лаунчера.
- **Клиент** — меню на Right Shift, HUD «Премиум», 30 модулей, ванильный шрифт Minecraft, изумрудная плетёная шляпа.
- **Modrinth** — каталог модов, ресурспаков и шейдеров с установкой в один клик.
- **Сборка** — автоматическая установка Minecraft и Fabric, выбор версии и папок модов.

## Загрузки 1.3.26

| Файл | Размер | SHA256 |
| --- | --- | --- |
| [Установщик](https://github.com/light-visual/nimbus-site/releases/download/v1.3.26/LightVisualLauncher-Setup-1.3.26.exe) | 91,1 МБ | `57B62EAB80FEC3D23444606F17143F5AA70C58325450BBDABD467CAA89950914` |
| [Portable ZIP](https://github.com/light-visual/nimbus-site/releases/download/v1.3.26/LightVisualLauncher-1.3.26-win32-x64.zip) | 123,1 МБ | `7D1112F18B2BAB08A6E743489CDDD8AB250C764884667BEAFB50C31AB105C7B7` |
| [Установщик ZIP](https://github.com/light-visual/nimbus-site/releases/download/v1.3.26/LightVisualLauncher-Setup-1.3.26.zip) | 91,1 МБ | `CB43F0793553C34EAF2DCE57C18D5CA53CCEAB5CDC27582E492B7FA8F2317030` |
| [Клиент 2.0.21](downloads/light-visual-1.21.11-2.0.21.jar) | 358 КБ | `52AD1F89BF63ADAF0165E80C977571AE53BAFC7059DA3BA66998C513B0BC20FA` |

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
