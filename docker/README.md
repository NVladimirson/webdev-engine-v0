# myproject — локальный тестовый стенд

```bash
cd docker
docker compose up -d --build
```

- Нужна строка в `/etc/hosts`: `127.0.0.1 a.test-crm.local c.test-crm.local`
- Админка (frontend) + API: http://myproject.local  (вход `v@rte.im` / `123456`)
- Кабинет: http://spa.myproject.local
- API без домена: http://localhost:8000/api
- Сервисы: `app` (php-fpm + ffmpeg), `queue` (queue:work), `scheduler` (schedule:work), `web`, `db`, `redis`.
  После правок в задачах бэкенда: `docker compose restart queue scheduler`.
- Фронты отдаются из `frontend/dist-test` и `cabinet/dist-test` (прод-сборки в `dist` не тронуты).
  Пересборка (в `node_modules/.bin` битые ссылки, поэтому сборщики вызываются напрямую;
  cabinet требует bookworm из-за бинарника node-sass):
  ```bash
  docker run --rm -u 1000:1000 -e HOME=/tmp -v "$PWD/../frontend:/app" -w /app node:18-bookworm \
    node node_modules/vite/bin/vite.js build --mode testcrm --outDir dist-test
  docker run --rm -u 1000:1000 -e HOME=/tmp -v "$PWD/../cabinet:/app" -w /app node:18-bookworm \
    node node_modules/@vue/cli-service/bin/vue-cli-service.js build --mode testcrm --dest dist-test
  ```
  Адреса берутся из `.env.testcrm` (VITE_API_URL / VITE_CABINET_URL, VUE_APP_API_URL / VUE_APP_CABINET_URL).
- MySQL: `localhost:3307`, БД `myproject`, пользователь `myproject` / `myproject` (root / root)
- Конфиг бэкенда: `backend.env` (подставляется как env, `backend/.env` не создаётся)

## Пересоздать БД с нуля

```bash
docker compose exec -T app php artisan migrate:fresh --seed --force
```
