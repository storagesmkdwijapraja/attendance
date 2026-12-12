===================================================================
ABSENSI SEKOLAH SUPABASE + GITHUB PAGES v1.1 — MODERN DASHBOARD
===================================================================

PEMBARUAN MODERN v1.1:
1. Sidebar Navigasi Gelap + Sticky Topbar + Drawer Responsif HP/Tablet.
2. Mode Gelap & Terang (Dark / Light Mode) tersimpan otomatis.
3. Dashboard Analitik Real-Time dari Supabase PostgreSQL:
   - Hero Welcome Banner dinamis + 4 Kartu KPI ber-progress bar
   - Grafik Batang Tren Kehadiran 7 Hari Terakhir (Siswa vs Guru)
   - Grafik Donut Persentase Kehadiran Harian
   - Feed Aktivitas Absensi Terbaru secara real-time
   - Kartu Tautan Cepat + QR Code + Salin URL 1-klik
4. Halaman Login Split-Screen elegan & Kiosk Scanner 2-kolom.
5. Absen Guru dengan GPS Haversine server-side (PostgreSQL RPC),
   Kamera Live + Fallback Kamera HP otomatis, & Supabase Storage.
6. Rekap dengan Lightbox Foto Selfie, Tautan Google Maps, & Ekspor CSV.

LANGKAH DEPLOY CEPAT (GRATIS & HTTPS OTOMATIS):
1. Buat project di https://supabase.com (region Singapore).
2. Buka "SQL Editor" -> "New Query" -> tempel isi "supabase_setup.sql" -> RUN.
   (Jika sudah menjalankan supabase_setup.sql pada versi v1.0 sebelumnya,
   Anda TIDAK perlu mengulang langkah ini—database tetap kompatibel!)
3. Buka "Project Settings" -> "API", salin Project URL & anon public key
   ke dalam file "config.js".
4. Upload "index.html", "config.js", dan folder "assets/" ke repository
   GitHub Pages Anda (timpa file lama jika update dari v1.0).
5. Aktifkan GitHub Pages di Settings -> Pages -> Branch: main -> / (root).

AKUN LOGIN BAWAAN (Segera ubah password admin di Panel Admin):
- Admin         : admin / admin123
- Petugas Piket : piket / piket123
- Guru Contoh   : 198501012010011001 / guru123
