# AutoGrader LJU — Penilai Asesmen Sumatif (AI Vision)

Aplikasi web frontend satu file (*zero-backend*) untuk mengoreksi **Lembar Jawaban Ujian (LJU)** SMP/MTs (format 50 soal, 3 kolom vertikal, pilihan ganda A–D & **Pilihan Ganda Kompleks / PGK**) menggunakan Gemini AI Vision.

Seluruh **API Key, kunci jawaban, hasil nilai, dan foto LJU** disimpan **100% lokal di browser perangkat Anda** (`localStorage` + `IndexedDB`) — tidak ada data siswa atau API Key yang disimpan di server mana pun.

---

## Fitur Utama
- **Pilihan Ganda Biasa & PG Kompleks (PGK)** dengan pilihan penilaian **A. Mutlak (*All-or-Nothing*)** atau **B. Skor Parsial (Proporsional)**.
- **Mode Hybrid Kamera (Mobile-First)**:
  - **Scan LJU Beruntun (Kamera Live)** dengan bingkai panduan 3 kolom, **Auto-Crop Bingkai**, **Perjelas Dokumen**, **Senter/Flash**, dan **Undo** *(aktif penuh saat dibuka melalui HTTPS seperti GitHub Pages)*.
  - **Kamera Bawaan HP** & **Pilih Foto Batch dari Galeri** (1 kelas 30–40 foto sekaligus) dengan fitur **Perjelas Dokumen Otomatis**.
- **Mode Turbo Paralel** (1–5 worker paralel) + kompresi otomatis cerdas (~180 KB per foto).
- **Modal Verifikasi Split-View** (zoom, drag-pan, putar 90°, navigasi *Sebelumnya/Berikutnya*, filter soal belum penuh).
- **Export Excel (`.xlsx`) 3 Sheet**: *Rekap Nilai* (dengan KKM & statistik), *Rincian Jawaban*, dan *Analisis Butir Soal* (tingkat kesukaran PG & PGK).
- **Auto-Save Penuh & Backup/Muat Pengaturan (`.json`)**.

---

## Cara Deploy Gratis ke GitHub Pages (2 Menit Tanpa Install Git)

> **PERINGATAN KEAMANAN:**
> **JANGAN PERNAH** mengunggah file `Gemini API.txt` atau `grader.backup-*.html` ke GitHub!
> Cukup unggah **5 file aplikasi saja**:
> 1. `index.html`
> 2. `manifest.json`
> 3. `icon.svg`
> 4. `.nojekyll`
> 5. `README.md`

### Langkah 1 — Buat Repository Baru di GitHub
1. Login ke [github.com](https://github.com) lalu klik tombol **`+` → New repository**.
2. Isi **Repository name**, misalnya: `autograder-lju`.
3. Pilih **Public** (wajib untuk GitHub Pages gratis), lalu klik **Create repository**.

### Langkah 2 — Upload 5 File Aplikasi
1. Pada halaman repository yang baru dibuat, klik tautan **"uploading an existing file"**.
2. Seret/pilih **hanya 5 file ini**:
   - `index.html`
   - `manifest.json`
   - `icon.svg`
   - `.nojekyll`
   - `README.md`
3. Klik tombol hijau **Commit changes**.

### Langkah 3 — Aktifkan GitHub Pages (HTTPS)
1. Masuk ke tab **Settings** → menu kiri **Pages**.
2. Pada bagian **Build and deployment → Branch**, pilih **`main`** dan folder **`/ (root)`**, lalu klik **Save**.
3. Tunggu 1–2 menit lalu refresh halaman Settings → Pages. Link HTTPS Anda akan muncul:
   ```text
   https://<username-github-anda>.github.io/autograder-lju/
   ```

### Langkah 4 — Pasang di Layar Utama HP (Seperti Aplikasi Android)
1. Buka link `https://...` tersebut di **Chrome HP**.
2. Ketuk menu titik tiga (`⋮`) di pojok kanan atas → pilih **Tambahkan ke layar utama / Install app**.
3. Masukkan Gemini API Key Anda di tab **1. Admin & Kunci** (tersimpan aman lokal di HP Anda).
4. Sekarang tombol **Scan LJU (Kamera Live)** akan menyala **`BERUNTUN • AKTIF`** lengkap dengan bingkai panduan & Auto-Crop!
