# ikes-catering-realtime-server

Realtime WebSocket server berbasis Node.js (`ws`) untuk aplikasi kasir (Point of Sales) **Ike's Catering** pada Tugas Besar Pemrograman Berorientasi Objek. Server ini menyiarkan notifikasi perubahan data ke client Java Swing agar tampilan ter-update tanpa refresh.

> Kode dasar bersumber dari repositori dosen pengampu: [fachrulpbm/realtime-websocket-server](https://github.com/fachrulpbm/realtime-websocket-server).

## Integrasi

- **WebSocket URL:** `ws://localhost:3000`
- **Endpoint notifikasi dari Application-Tier (PHP):** `POST http://localhost:3000/notify`
- **Modul terkait:** Kategori Paket, Paket, Pengguna, dan Laporan

## Repository Terkait

- Client-Tier (Java Swing): [ikes-catering-client-swing](https://github.com/sherinnairaylss19/ikes-catering-client-swing)
- Application-Tier (PHP Native): [ikes-catering-application-php](https://github.com/sherinnairaylss19/ikes-catering-application-php)
- Data-Tier (MySQL): [ikes-catering-data-tier](https://github.com/sherinnairaylss19/ikes-catering-data-tier)

## Menjalankan

```bash
cd C:\xampp\htdocs\ikes-catering-realtime-server
npm install
node server.js