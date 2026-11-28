# Community Connectivity Analyzer

Community Connectivity Analyzer adalah aplikasi web untuk menganalisis
keterhubungan antaranggota komunitas menggunakan konsep matematika diskrit,
khususnya teori graf. Anggota direpresentasikan sebagai simpul (*vertex*) dan
hubungan antaranggota sebagai sisi (*edge*) pada graf `G = (V, E)`.

Aplikasi ini dikembangkan untuk kebutuhan UAS Matematika Diskrit. Seluruh
algoritma graf diimplementasikan sendiri menggunakan Python; Cytoscape.js hanya
digunakan untuk visualisasi.

---

## Latar Belakang

Dalam sebuah komunitas, hubungan antaranggota membentuk jaringan yang dapat
memiliki struktur kompleks. Pengelola komunitas sering kesulitan mengetahui:

- anggota yang tidak memiliki koneksi;
- kelompok anggota yang terpisah satu sama lain;
- jalur hubungan terpendek antara dua anggota.

Aplikasi ini membantu menjawab pertanyaan tersebut melalui perhitungan degree,
deteksi anggota terisolasi, connected components, dan shortest path pada graf
tak berbobot.

---

## Fitur Utama

- Menambahkan dan menghapus anggota.
- Menambahkan dan menghapus relasi antaranggota.
- Memuat data contoh: 6 anggota dan 5 relasi.
- Menghitung degree setiap anggota.
- Mengidentifikasi anggota dengan degree 0 sebagai anggota terisolasi.
- Menemukan connected components menggunakan DFS.
- Mencari jalur terpendek menggunakan BFS.
- Menampilkan graf, penanda anggota terisolasi, dan sorotan jalur terpendek
  dengan Cytoscape.js.
- Mereset seluruh data graf yang sedang digunakan.

---

## Teknologi yang Digunakan

| Komponen | Teknologi |
|---|---|
| Backend | Python 3.x |
| Web framework | Flask 3.1.3 |
| Frontend | HTML5, CSS3, JavaScript |
| Visualisasi graf | Cytoscape.js 3.35.0 (file lokal di `static/vendor/`) |
| Pertukaran data | JSON |
| Penyimpanan sementara | Browser `localStorage` |
| Pengujian Python | pytest |
| Pengujian JavaScript | Node.js `node:test` |
| Pengujian browser | Chrome/Chromium melalui Chrome DevTools Protocol |
| Production server | Gunicorn 23.0.0 |
| Hosting yang direkomendasikan | Render Free Web Service |

Aplikasi ini **tidak menggunakan database**, tidak menggunakan sistem
autentikasi, dan tidak mengambil data dari platform eksternal.

---

## Arsitektur Singkat

```text
Browser
├── HTML + CSS + JavaScript
├── localStorage (data graf aktif)
└── Cytoscape.js (visualisasi saja)
        |
        | HTTP / JSON
        v
Flask
├── routes/graph_routes.py (endpoint API)
└── graph/algorithms.py (validasi + seluruh algoritma graf)
        |
        v
JSON response
        |
        v
Frontend menampilkan hasil analisis dan memperbarui visualisasi
```

Backend bersifat **stateless**: setiap request analisis membawa data graf yang
dibutuhkan, lalu hasilnya dikembalikan dalam format JSON. Backend tidak
menyimpan salinan permanen data komunitas.

---

## Prasyarat

- Python 3.9 atau lebih baru. Lingkungan pengembangan yang digunakan adalah
  Python 3.12.
- `pip` untuk menginstall dependency Python.
- Node.js 22 atau lebih baru hanya diperlukan untuk unit test JavaScript dan
  harness E2E/QA.
- Chrome atau Chromium hanya diperlukan untuk E2E/QA. Secara default harness
  memakai `/usr/bin/google-chrome`; lokasi lain dapat diatur melalui environment
  variable `CHROME_PATH`.
- Tidak memerlukan database, akun pengguna, atau layanan eksternal.

---

## Instalasi Lokal

Jalankan perintah berikut dari direktori root proyek:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Pada Windows, aktifkan virtual environment dengan:

```bash
.venv\Scripts\activate
```

Untuk menjalankan seluruh pengujian, install juga dependency development:

```bash
python -m pip install -r requirements-dev.txt
```

`requirements-dev.txt` sudah memuat `-r requirements.txt`, sehingga dependency
production dan development tetap konsisten.

---

## Menjalankan Flask Secara Lokal

Gunakan Flask development server:

```bash
flask --app app run --debug
```

Aplikasi dapat dibuka di `http://127.0.0.1:5000/`.

Alternatif lain:

```bash
python app.py
```

Catatan: `app.py` menggunakan `debug=True` hanya pada blok entry point langsung.
Gunakan perintah ini hanya untuk development. Untuk menjalankan aplikasi tanpa
debug server, gunakan Gunicorn seperti di bawah ini.

---

## Menjalankan Gunicorn Secara Lokal

Setelah dependency production terpasang:

```bash
gunicorn app:app --bind 127.0.0.1:8000 --workers 1 --timeout 120
```

Kemudian buka `http://127.0.0.1:8000/`.

`app:app` berarti modul `app.py` dengan objek Flask bernama `app`. Perintah ini
tidak menjalankan blok `if __name__ == "__main__"` pada `app.py`, sehingga debug
mode tidak aktif.

---

## Pengujian

Jalankan seluruh perintah dari direktori root proyek.

| Jenis pengujian | Perintah |
|---|---|
| Python: algoritma, API, dan aset | `.venv/bin/pytest` |
| Unit JavaScript | `node --test tests/js` |
| E2E browser | `node tests/e2e/run_e2e.js` |
| QA responsivitas dan aksesibilitas | `node tests/e2e/run_qa.js` |

Catatan untuk E2E/QA:

- memerlukan Node.js 22+, `.venv/` dengan Flask terpasang, serta
  Chrome/Chromium;
- harness membuat profil Chrome sementara dan membersihkannya setelah selesai;
- `CHROME_PATH` dapat diatur jika Chrome tidak berada di
  `/usr/bin/google-chrome`;
- skrip QA mencatat temuan responsivitas/aksesibilitas untuk ditinjau; exit code
  `1` menandakan ada temuan yang perlu diperiksa.

Harness E2E/QA menjalankan Flask dengan `debug=False` dan
`use_reloader=False`, sehingga tidak mengubah perilaku production aplikasi.

---

## Deployment ke Render Free

1. Push repository ke penyedia Git yang terhubung dengan akun Render.
2. Di Render, buat **New Web Service** dan pilih repository tersebut.
3. Pilih runtime Python dan pastikan root directory adalah root proyek.
4. Gunakan Build Command berikut:

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Gunakan Start Command berikut:

   ```bash
   gunicorn app:app --bind 0.0.0.0:$PORT --workers 1 --timeout 120
   ```

6. Environment variable opsional:

   ```text
   PYTHONUNBUFFERED=1
   ```

   Variabel ini membantu log Python/Gunicorn tampil lebih cepat. Render
   menyediakan `PORT` secara otomatis; aplikasi tidak memerlukan environment
   variable lain untuk berjalan.

7. Setelah deploy, verifikasi:
   - halaman utama `GET /` dapat dibuka;
   - data contoh dapat dimuat;
   - analisis dan shortest path dapat dijalankan;
   - file CSS, JavaScript, dan `static/vendor/cytoscape.min.js` dapat dimuat.

Tidak diperlukan `Procfile`, `render.yaml`, `config.py`, atau database. Konfigurasi
produksi cukup diisi melalui dashboard Render dengan perintah di atas.

---

## Penyimpanan Data dan Keterbatasan

### Persistensi data

- Data graf aktif disimpan di browser menggunakan `localStorage` dengan key
  `communityConnectivityAnalyzer.graph`.
- Data disimpan pada browser dan perangkat pengguna yang sama.
- Data **tidak tersinkronisasi** antarperangkat, browser, atau profil browser.
- Menghapus data browser/private browsing dapat menghilangkan data yang tersimpan.
- Tidak ada database, autentikasi, atau penyimpanan permanen di server.
- Backend hanya memproses JSON per request dan tidak menyimpan data komunitas.

### Keterbatasan aplikasi yang diketahui

- Model graf hanya mendukung graf tidak berarah dan tidak berbobot.
- Self-loop dan relasi duplikat ditolak.
- Shortest path dihitung berdasarkan jumlah sisi, bukan bobot atau kualitas
  hubungan.
- Tidak tersedia registrasi/login, banyak komunitas, integrasi media sosial,
  atau pengambilan data eksternal.
- Identitas vertex di backend adalah `id` yang unik. Frontend dan `localStorage`
  juga menolak nama anggota duplikat secara case-insensitive.
- Jika `cytoscape.min.js` gagal dimuat, analisis dan shortest path tetap dapat
  dijalankan, tetapi visualisasi graf dinonaktifkan.
- Konfigurasi deployment disimpan di dashboard Render, bukan di file konfigurasi
  khusus dalam repository.

---

## Ringkasan Perintah Penting

```bash
# Development
python -m pip install -r requirements-dev.txt
flask --app app run --debug

# Production lokal
gunicorn app:app --bind 127.0.0.1:8000 --workers 1 --timeout 120

# Pengujian
.venv/bin/pytest
node --test tests/js
node tests/e2e/run_e2e.js
node tests/e2e/run_qa.js
```
