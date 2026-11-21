# Копикэш — только фронт (handoff для бэка)

Фронт живёт в **HTML/JS/CSS**, контракт — в [contract.md](https://github.com/a05314158/advisor/blob/89729e00c3041abeb2977dd589a3a2b36b8fddb0/docs/contract.md).  
Ветка **`frontend/kopicash`** — без Python: только статика. Бэк подключается по [integration-static.md](integration-static.md) и контракту.

## Файлы фронта

| Область | Файлы |
|--------|--------|
| Оболочка | `wallet.html`, `welcome.html` |
| Логика кошелька | `static/wallet-shell.js`, `static/checkout.js`, `static/carousel-fan.js` |
| Кэшбэк / план | `wallet-cashback.js` |
| Стили | `static/wallet-shell.css`, `tokens.css`, `checkout.css`, `planner.css`, `type.css` |
| PWA | `static/manifest.webmanifest`, `static/sw.js`, `static/kopicash-logo.png`, `static/pwa-icon-*.png` |
| Банки (карусель) | `static/banks/*.png` |

Приёмка разметки: `python -m unittest test_wallet_page -v`.

## Эндпоинты, которые уже вызывает UI

### Сессия
- `GET /api/auth/me`
- `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/guest`, `POST /api/auth/logout`

### Карты и каталог
- `GET /api/cards`, `GET /api/meta`
- `GET/PUT/DELETE /api/me/cards/{id}`
- `GET/POST/DELETE /api/me/manual-cards`, `POST /api/me/manual-cards` → `{cardId}`
- `PUT/DELETE /api/me/usual-card`

### Покупка
- `POST /api/recommendations` (`scope: mine`)
- `POST /api/me/purchases` (`categoryId`, `amountKopecks`, `chosenCardId`, `requestId`)

### Статистика и фактический кэшбэк (месячная сводка + журнал)
- `GET /api/me/stats?month=YYYY-MM` — поля `actualCashbackKopecks`, `actualCashbackCount`, `purchases[].id`, `purchases[].actualCashbackKopecks`, `cards[].actualCashback*`
- `PUT /api/me/purchases/{purchaseId}/cashback` — тело `{amountKopecks: number|null}`
- `POST /api/me/stats/comment` (кнопка «Разобрать месяц» в профиле)

### Месячные условия и план
- `POST /api/me/cashback-screenshot`, `POST /api/me/cashback-confirm`
- `POST /api/me/cashback-plan` (`month`, `spendingMonth`, опционально `spending[]`)

Ошибки: фронт читает `error.message` и коды из `API_CODE_TEXT` в `wallet.html`.

## Ожидается по контракту (UI ещё не подключён)

Бэк реализует по разделу [«Подтверждение покупки и Web Push»](https://github.com/a05314158/advisor/blob/89729e00c3041abeb2977dd589a3a2b36b8fddb0/docs/contract.md#%D0%BF%D0%BE%D0%B4%D1%82%D0%B2%D0%B5%D1%80%D0%B6%D0%B4%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D0%BE%D0%BA%D1%83%D0%BF%D0%BA%D0%B8-%D0%B8-web-push):

- `POST/GET /api/me/purchase-drafts`, `GET …/{id}`, `PUT …/{id}/decision`
- `GET/PUT/DELETE /api/me/push`, `POST /api/me/push/status`
- Эталон UI+бэка: ветка `feature/purchase-reminders` (`purchase-reminders.js`)

Также из integrated-ветки (при необходимости):

- `POST /api/me/purchase-plan`
- `GET/PUT /api/me/cards/{card}/cashback-reconciliation`

## PWA

`static/sw.js` не кэширует `/api/`. Push — после появления `GET /api/me/push` (`publicKey`) и подключения `purchase-reminders.js`.

## Локальный просмотр

Нужен любой HTTP с проксированием API (стенд команды или `python -m advisor` из общей ветки бэка). Статика отдаётся с того же origin, что и `/api/*`, из‑за cookie `advisor_session`.