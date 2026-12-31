# Skill Poster Edukasi Anak (`skill-poster-edukasi`)

Agent skill siap pakai untuk merancang dan membuat **poster edukasi anak vertikal (9:16)** bergaya pastel ceria yang bisa dipersonalisasi dengan **nama & foto anak**.

Cocok dipakai untuk membuat:
- Poster belajar balita & PAUD (alfabet, angka, bentuk, warna, hewan, benda, tubuh, transportasi).
- Poster edukasi islami anak (gerakan sholat, tata cara wudhu, sholat 5 waktu, rukun iman, rukun islam).
- Seri poster tema baru (buah & sayur, profesi, tata surya, huruf hijaiyah, doa harian, emosi, dll.) dengan **gaya visual yang konsisten**.

---

## Struktur Repositori

```text
skill-poster-edukasi/
├── SKILL.md       # Instruksi skill untuk AI agent (standar skills.sh)
├── README.md      # Panduan lengkap penggunaan
└── .gitignore     # Mengabaikan file lokal seperti .DS_Store dan contoh-poster/
```

> Catatan: Folder `contoh-poster/` sengaja dimasukkan ke `.gitignore` agar foto pribadi anak atau aset referensi pribadi tetap tersimpan di komputer lokal dan tidak ikut ter-publish ke repositori publik.

---

## Cara Menggunakan

### 1. Install sebagai Agent Skill (`npx skills`)

Jika memakai ekosistem [skills.sh](https://skills.sh/) (Claude Code, Antigravity, Cursor, dll.):

```bash
# Install di project saat ini
npx skills add staffbiasa/skill-poster-edukasi

# Atau install global (tersedia di semua project)
npx skills add staffbiasa/skill-poster-edukasi -g
```

### 2. Gunakan Langsung Tanpa CLI

1. Clone atau download repositori ini:
   ```bash
   git clone https://github.com/staffbiasa/skill-poster-edukasi.git
   ```
2. Berikan file [`SKILL.md`](SKILL.md) ke AI agent pilihanmu (atau salin isinya ke instruksi/system prompt).
3. Saat membuat gambar di generator gambar (Gemini Image / Nano Banana, ChatGPT, Midjourney, dll.), kamu bisa menambahkan **1 gambar referensi gaya** pribadi dan **foto anak** jika ingin dipersonalisasi.

---

## Contoh Prompt Siap Pakai

```text
Gunakan skill poster-edukasi-anak untuk membuat prompt poster edukasi "BUAH & SAYUR"
dwibahasa (Indonesia & Inggris), grid 4×4, dengan nama anak "AYRA".
Sertakan 8 buah dan 8 sayur yang populer untuk balita.
```

```text
Buatkan poster edukasi islami "DOA HARIAN" dengan layout urutan bernomor 2 kolom
(6 doa pendek) bergaya pastel lembut dengan lentera dan siluet masjid, tanpa foto anak.
```

```text
Buatkan poster "PROFESI" menggunakan layout grid 4×4,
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
- **Cetak:** rasio `9:16` (`1530 × 2720 px`) tajam untuk ukuran hingga sekitar A4/A3 dengan penyesuaian margin; upscale jika ingin mencetak lebih besar.

## Lisensi & Kontribusi

Silakan *fork*, gunakan, dan kembangkan skill ini untuk kebutuhan belajar anak maupun komunitas. Jika menambahkan template/archetype baru, kirim *pull request* dengan memperbarui `SKILL.md` dan `README.md`.
