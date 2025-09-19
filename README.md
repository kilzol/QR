# QR-Gen (Offline)

Offline Node.js + EJS app using XAMPP's MySQL. Insert items, view admin panel with QR codes, and scan to get JSON. Works fully offline.

## Prerequisites
- XAMPP running MySQL (MariaDB)
- Node.js 18+
- Import provided SQL into database `qr`

## Configure
Create a `.env` file (optional):
```
APP_PORT=3000
DB_HOST=127.0.0.1
DB_USER=root
DB_PASSWORD=
DB_NAME=qr
SESSION_SECRET=change_this_secret_offline
ADMIN_USERNAME=admin
# ADMIN_PASSWORD_HASH is optional; defaults to hash('admin123')
```

## Install
```
npm install
```

## Run
```
npm run dev
```
Visit `http://localhost:3000/form`.

- Admin panel: `http://localhost:3000/admin` (login)
- Default creds: admin / admin123 (change via env)
- QR points to `/api/item/:id` which returns JSON

## Notes
- Bootstrap assets are copied into `public` for offline use
- Uses `mysql2` pool, `express-session`, `qrcode` for QR generation
