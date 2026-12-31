# Skill Poster Edukasi Anak (`skill-poster-edukasi`)

Agent skill siap pakai untuk merancang dan membuat **poster edukasi anak ukuran cetak A3 portrait (`297 × 420 mm`, rasio `1:1.414`)** bergaya pastel ceria, lengkap dengan **daftar pilihan materi siap generate** dan **Alat Ajaib Integrasi Foto** agar foto anak menyatu natural dengan desain.

Cocok dipakai untuk membuat:
- Poster belajar balita & PAUD (alfabet, angka, bentuk, warna, hewan, benda, tubuh, transportasi).
- Poster edukasi islami anak (gerakan sholat, tata cara wudhu, sholat 5 waktu, rukun iman, rukun islam).
- Seri poster tema baru (buah & sayur, profesi, tata surya, huruf hijaiyah, doa harian, emosi, dll.) dengan **gaya visual yang konsisten**.

---

## Struktur Repositori

```text
skill-poster-edukasi/
├── index.html                   # Web app sederhana (pilih materi & foto → prompt A3 siap salin)
├── SKILL.md                     # Instruksi skill untuk AI agent (standar skills.sh)
├── README.md                    # Panduan lengkap penggunaan
├── referensi/
│   └── materi-paud.json         # Katalog olahan 469 materi PAUD Kemendikdasmen (usia, elemen, tema, URL)
└── .gitignore                   # Mengabaikan file lokal seperti .DS_Store dan contoh-poster/
```

> Catatan: Folder `contoh-poster/` sengaja dimasukkan ke `.gitignore` agar foto pribadi anak atau aset referensi pribadi tetap tersimpan di komputer lokal dan tidak ikut ter-publish ke repositori publik.

---

## Cara Menggunakan (Pilih yang Paling Mudah)

### Opsi 0 — Paling Praktis: Pakai Web App Sederhana (`index.html`)

Tinggal **pilih materi → pilih foto anak → klik Salin Prompt → Buka Gemini**. Tanpa coding, tanpa install, dan foto **tidak diunggah ke server mana pun** (100% di browser lokal).

- **Langsung di laptop:** download / clone repo ini, lalu klik dua kali file [`index.html`](index.html).
- **Online via GitHub Pages:** buka *Settings → Pages → Source: Deploy from a branch (`main` / root)* di repo GitHub agar orang lain bisa membukanya langsung lewat link browser (`https://staffbiasa.github.io/skill-poster-edukasi/`).

### Opsi A — Pakai Langsung di **Gemini** (Tanpa Install!)

Cukup dari browser HP atau laptop, tidak perlu coding atau terminal:

#### Cara 1: Simpan sebagai **Gem** (Sekali Setup, Pakai Berkali-kali)
1. Buka file [`SKILL.md`](SKILL.md) di halaman repo ini.
2. Klik tombol **Copy raw file** (ikon salin di pojok kanan atas teks `SKILL.md`).
3. Buka [gemini.google.com](https://gemini.google.com), lalu pilih menu **Gems** → **New Gem / Buat Gem**.
4. Isi nama Gem, misalnya: `Pembuat Poster Edukasi Anak`.
5. **Tempel (Paste)** isi `SKILL.md` yang tadi disalin ke kolom **Instructions / Instruksi**.
6. Klik **Save / Simpan**. Selesai!

#### Cara 2: Langsung Upload di Chat Gemini
1. Download file `SKILL.md` (buka [`SKILL.md`](SKILL.md) → klik tombol **Download raw file**).
2. Buka [gemini.google.com](https://gemini.google.com), klik tombol **+** / **Upload**, lalu pilih file `SKILL.md`.
3. Langsung tulis poster apa yang ingin dibuat (lihat contoh di bawah).

#### Cara Memakai di Gemini (3 Langkah)
1. Buka Gem **Pembuat Poster Edukasi Anak** (atau chat yang sudah di-upload `SKILL.md`).
2. *(Opsional)* Upload **1 foto anak** yang jelas jika ingin wajah anak muncul di poster, plus tulis **nama panggilan anak**.
3. Saat Gemini menampilkan **daftar materi poster**, cukup balas angkanya (misalnya `1` untuk Alfabet atau `10` untuk Gerakan Sholat), lalu tulis nama anak dan upload **1 foto anak** jika ingin dipersonalisasi.
   Skill akan otomatis menerapkan **Alat Ajaib Integrasi Foto** (hapus latar rapi, selaraskan warna & cahaya pastel, sesuaikan posisi dengan pose duduk/berdiri, serta beri bayangan & layer kedalaman agar menyatu dengan desain).
   Contoh kalimat langsung (tanpa lewat daftar):
   - **Poster umum:** `Buatkan gambar poster A3 edukasi anak "BUAH & SAYUR" bahasa Indonesia dan Inggris, nama anak "AYRA".`
   - **Poster islami:** `Buatkan gambar poster A3 edukasi islami "DOA HARIAN" isi 6 doa pendek, tanpa foto anak.`
   - **Pakai referensi gaya sendiri:** *(upload 1 contoh poster)* lalu ketik `Buatkan gambar poster A3 "PROFESI" dengan gaya mirip gambar ini, bahasa Indonesia saja.`

> **Tips:** Jika Gemini hanya membalas dengan teks *prompt*, cukup balas: **"Tolong langsung buatkan gambarnya berdasarkan prompt di atas."**

---

### Opsi B — Untuk Pengguna AI Coding Agent (`npx skills`)

Jika memakai ekosistem [skills.sh](https://skills.sh/) (Claude Code, Antigravity, Cursor, Gemini CLI, dll.):

```bash
# Install di project saat ini
npx skills add staffbiasa/skill-poster-edukasi

# Atau install global (tersedia di semua project)
npx skills add staffbiasa/skill-poster-edukasi -g
```

Atau clone manual:
```bash
git clone https://github.com/staffbiasa/skill-poster-edukasi.git
```

---

## Contoh Prompt Tambahan

```text
Buatkan gambar poster edukasi "BUAH & SAYUR" dwibahasa (Indonesia & Inggris),
grid 4×4, dengan nama anak "AYRA". Sertakan 8 buah dan 8 sayur populer untuk balita.
```

```text
Buatkan gambar poster edukasi islami "DOA HARIAN" dengan layout urutan bernomor
2 kolom (6 doa pendek), gaya pastel lembut dengan lentera dan siluet masjid, tanpa foto anak.
```

```text
Buatkan gambar poster "PROFESI" menggunakan layout grid 4×4,
bahasa Indonesia saja, ramah anak usia 3–5 tahun.
```

---

## Ringkasan 6 Archetype Layout

| No | Archetype | Cocok Untuk |
| --- | --- | --- |
| 1 | **Grid Kartu** | Alfabet (5×5+1), hewan (4×4), benda (4×4), bentuk & warna (3×3) |
| 2 | **Kartu 2 Kolom Lebar** | Angka, berhitung, pecahan, nilai tempat |
| 3 | **Urutan Bernomor** | Gerakan sholat, tata cara wudhu, rukun iman, rukun islam |
| 4 | **Banner Baris Horizontal** | Waktu sholat, rutinitas harian, jadwal belajar |
| 5 | **Adegan Berlapis** | Transportasi (Udara/Darat/Laut), habitat hewan |
| 6 | **Diagram Berlabel Foto** | Bagian tubuh, anggota wajah, pakaian |

---

## Tips Personalisasi & Cetak

- **Foto anak:** gunakan foto beresolusi jelas dengan pencahayaan merata dan pose berbeda (berdiri, duduk, tertawa) agar hasil *cutout* terlihat natural.
- **Tanpa foto:** cukup hapus bagian banner nama & slot foto pada prompt, lalu ganti dengan maskot kartun ramah anak.
- **Privasi:** simpan foto anak dan poster hasil personalisasi di folder lokal yang di-ignore (`contoh-poster/`).
- **Cetak:** format default **A3 portrait** (`297 × 420 mm`, rasio `1:1.414`, target cetak tajam `3508 × 4961 px` @ 300 DPI) dengan margin aman ±12–15 mm di tepi. Jika hasil generator beresolusi lebih rendah, upscale sebelum dicetak ukuran A3 penuh.

## Sumber Referensi Materi

Pembuatan dan validasi substansi materi edukasi anak (bahasa ramah balita/PAUD, stimulasi perkembangan, dan nilai karakter seperti *7 Kebiasaan Anak Indonesia Hebat*) merujuk pada:

- **PAUDPEDIA — Direktorat PAUD, Kemendikdasmen RI:** [https://paudpedia.kemendikdasmen.go.id/](https://paudpedia.kemendikdasmen.go.id/)
- **Rumah Pendidikan — Materi Sumber Belajar Jenjang PAUD (Kemendikdasmen RI):** [https://pusatinformasi.rumahpendidikan.kemendikdasmen.go.id/hc/id/articles/52341540917401-Materi-Sumber-Belajar-Jenjang-Pendidikan-Anak-Usia-Dini-PAUD](https://pusatinformasi.rumahpendidikan.kemendikdasmen.go.id/hc/id/articles/52341540917401-Materi-Sumber-Belajar-Jenjang-Pendidikan-Anak-Usia-Dini-PAUD)
  - **469 materi** sudah dirapikan menjadi katalog JSON di [`referensi/materi-paud.json`](referensi/materi-paud.json) — terbagi atas **3 kelompok usia** (`3–4 Tahun`: 71, `4–5 Tahun`: 189, `5–6 Tahun`: 209), **3 elemen CP PAUD** (Nilai Agama & Budi Pekerti, Jati Diri, Literasi/Matematika/STEAM), dan **6 tema utama** (*Makhluk Ciptaan Tuhan, Diri Sendiri, Lingkungan, Indonesia Negeriku, Pekerjaan, Makanan & Minuman*).
- **Kelompok Usia 0–2 Tahun:** mengacu pada **STPPA (Standar Tingkat Pencapaian Perkembangan Anak)** Kemendikdasmen (tahapan `0–3`, `3–6`, `6–9`, `9–12`, `12–18`, dan `18–24` bulan) untuk stimulasi sensorik, motorik, bahasa, dan kata pertama.

> Repositori ini adalah proyek komunitas independen (tidak berafiliasi resmi dengan Kemendikdasmen) dan tidak menyertakan logo instansi.

## Lisensi & Kontribusi

Silakan *fork*, gunakan, dan kembangkan skill ini untuk kebutuhan belajar anak maupun komunitas. Jika menambahkan template/archetype baru, kirim *pull request* dengan memperbarui `SKILL.md` dan `README.md`.
