# Копикэш — фронт (ветка `frontend/kopicash`)

Только UI: выбор карты, кошелёк, кэшбэк, PWA-оболочка. **Серверного кода в этой ветке нет** — API подключает команда бэка по контракту.

| Документ | Назначение |
|----------|------------|
| [docs/frontend-handoff.md](docs/frontend-handoff.md) | Какие `/api/*` вызывает JavaScript |
| [docs/integration-static.md](docs/integration-static.md) | Как отдать статику и проксировать API |
| [docs/contract.md](docs/contract.md) | Локальная копия HTTP-контракта (актуальнее на [GitHub](https://github.com/a05314158/advisor/blob/89729e00c3041abeb2977dd589a3a2b36b8fddb0/docs/contract.md)) |

## Состав

- `wallet.html`, `welcome.html`, `wallet-cashback.js`
- `static/` — стили, скрипты, лого, manifest, service worker, иконки банков

## Проверка

```bash
python -m unittest test_wallet_page -v
```

## Full-stack

Ветка **`main`** в том же репозитории — прежний монолит FastAPI + деплой на staging. Эта ветка не обновляет `deploy/staging`.