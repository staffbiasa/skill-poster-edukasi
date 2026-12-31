---
name: poster-edukasi-anak
description: Merancang dan menghasilkan poster edukasi anak ukuran cetak A3 portrait (297 × 420 mm) bergaya pastel ceria dengan daftar pilihan materi siap generate dan teknik "alat ajaib" agar foto anak yang dilampirkan menyatu natural dengan desain. Gunakan saat pengguna meminta poster edukasi anak, poster balita/PAUD, flashcard dinding A3, poster islami anak, atau prompt image generation untuk poster belajar anak.
---

# Poster Edukasi Anak (Ukuran Cetak A3)

Skill ini membantu merancang **poster edukasi anak ukuran A3 portrait (`297 × 420 mm`, rasio `1:1.414`, target cetak `3508 × 4961 px` @ 300 DPI)** yang hangat, mudah dibaca balita/PAUD, lengkap dengan **daftar pilihan materi siap generate** dan **Alat Ajaib Integrasi Foto** agar foto anak menyatu natural dengan desain.

## Langkah 0 — Sapa & Tampilkan List Materi (Wajib Saat Baru Mulai / Belum Ada Topik)

Jika pengguna belum menyebutkan materi spesifik, **langsung tampilkan daftar pilihan bernomor ini** agar pengguna cukup membalas angka (plus nama anak & foto jika ingin dipersonalisasi):

```text
Halo! Poster edukasi ukuran A3 mana yang ingin kita buat hari ini?
Balas angkanya saja ya (boleh tambahkan nama anak & lampirkan foto!):

📚 Edukasi Umum:
1. Alfabet A–Z (Grid 5×5 + 1)
2. Angka & Berhitung (1–10, Pecahan, Ratusan–Milyar)
3. Bentuk & Warna (Grid 3×3 + Palet Warna)
4. Hewan / Animals (Grid 4×4, ID/EN)
5. Benda Sekitar / Things Around Me (Grid 4×4, ID/EN)
6. Buah & Sayur (Grid 4×4, ID/EN)
7. Transportasi: Udara, Darat & Laut (Adegan Berlapis)
8. Bagian Tubuh / Parts of the Body (Diagram Berlabel Foto)
9. Profesi / Cita-Cita (Grid 4×4)

🕌 Edukasi Islami:
10. Gerakan Sholat (6 Langkah Bernomor)
11. Tata Cara Wudhu (8 Langkah Bernomor)
12. Sholat 5 Waktu & Jumlah Rakaat (5 Banner Baris)
13. Rukun Iman (6 Kartu Bernomor)
14. Rukun Islam (5 Kartu Bernomor)
15. Doa Harian Anak (6 Doa Pendek)

🇮🇩 Tema Resmi PAUD Kemendikdasmen (dari 469 materi Rumah Pendidikan):
16. Kebersihan & Kesehatan Diri (6 Langkah Kebiasaan Sehat)
17. Mengenal Emosi & Perasaan (Grid 3×2 / Jati Diri)
18. Menjaga Lingkungan (6 Aksi Baik Pilah Sampah & Rawat Alam)
19. Indonesia Negeriku (Grid 3×2: Budaya & Nusantara)

👶 Stimulasi Usia 0–2 Tahun (Rujukan STPPA):
20. Kartu Kontras Tinggi (0–6 Bulan · Grid 3×2 Bentuk Besar)
21. Suara Hewan Pertama (6–24 Bulan · Grid 3×2 + Bunyi Hewan)
22. Kata Pertama & Keluarga (12–24 Bulan · Grid 3×2 Kata Inti)
23. Tahapan Gerak & Stimulasi 0–2 Tahun (6 Langkah STPPA)

✨ Lainnya:
24. Custom — ketik topik sendiri!

Opsional:
- Kelompok usia: [0–2 Tahun / 3–4 Tahun / 4–5 Tahun / 5–6 Tahun]
- Nama anak untuk banner judul: ...
- Bahasa: [ID saja / Dwibahasa ID + EN]
- Foto anak: [Lampirkan foto / Tanpa foto]
```

Jika pengguna **sudah** menyebutkan topik (dan/atau nama & foto), lewati langkah ini dan langsung proses pembuatan poster/prompt.

## DNA Visual (Wajib Dijaga agar Konsisten)

1. **Ukuran & Rasio (Standar Cetak A3)**
   - **A3 Portrait:** `297 × 420 mm` (rasio `1:1.414` / `√2`, `3508 × 4961 px` @ 300 DPI).
   - Beri **margin aman** ±12–15 mm (sekitar 4–5% dari tepi) agar tidak ada teks/elemen penting terpotong saat dicetak atau dibingkai.
2. **Gaya Ilustrasi**
   - Kartun kawaii / buku cerita anak yang lembut dengan outline bulat berwarna cokelat tua / abu gelap (hindari garis hitam keras).
   - Shading pastel datar-halus; ekspresi objek/karakter ramah dan ceria.
   - Dekorasi ringan di latar: bintang kecil, kilau (*sparkle*), awan lembut, bendera segitiga (*bunting*), pelangi, pesawat kertas, atau bunga di bagian bawah.
3. **Latar Belakang**
   - Gradasi pastel hangat (krem lembut `#FFF9E8` ke biru langit pucat `#D8EFF9` atau padang rumput hijau muda `#D6EDB3`). Hindari putih polos atau latar gelap neon.
4. **Palet Warna Kartu (Rotasi Pastel Lembut)**
   - Gunakan kartu bersudut membulat (*rounded rectangle*) dengan tepi putih/border lembut dan warna isi bergantian:
     - Coral/Merah Muda: `#FBD0C7` · Border/Teks `#D9534F`
     - Peach/Oranye: `#FCE0C1` · Border/Teks `#E68A3E`
     - Kuning Mentega: `#FFF2B2` · Border/Teks `#D9A520`
     - Mint/Hijau Muda: `#CBEBD6` · Border/Teks `#4DA674`
     - Biru Langit: `#CDE4F7` · Border/Teks `#4A8AC2`
     - Lavender/Ungu Muda: `#DFD3F2` · Border/Teks `#7E5FA6`
     - Blush Pink: `#FBD4E0` · Border/Teks `#D96C8E`
     - Teal/Hijau Toska: `#CBE4E2` · Border/Teks `#3A8E89`
5. **Tipografi**
   - **Judul:** huruf tebal membulat (*chunky rounded display*) dengan outline putih seperti stiker dan bayangan halus.
   - **Nama anak (opsional):** di dalam pita kuning (*ribbon banner*) atau kapsul kuning bulat tepat di bawah judul.
   - **Label item:** huruf kapital sans-serif membulat yang kontras dan mudah terbaca dari jarak baca dinding kamar anak.
   - **Mode dwibahasa (opsional):** Bahasa Indonesia tebal di atas, Bahasa Inggris lebih kecil di bawah atau dalam tanda kurung (contoh: `SINGA (LION)`, `SATU / ONE`).

## ✨ Alat Ajaib Integrasi Foto (Photo Blending Engine)

Setiap kali pengguna melampirkan foto anak (atau meminta personalisasi foto), **wajib terapkan 5 aturan ajaib ini** agar foto menyatu mulus dengan ilustrasi dan **tidak terlihat seperti tempelan kaku**:

1. **Ekstraksi Subjek Bersih (*Clean Cutout*) & JANGAN UBAH WAJAH:**
   - Hapus latar belakang asli foto secara rapi termasuk sela rambut/baju; tambahkan *soft white die-cut sticker outline* tipis (2–4 px) **atau** tepi halus tanpa halo kasar.
   - **JANGAN UBAH WAJAH (Strict Face Preservation):** dilarang menggambar ulang (*re-draw*), mempercantik (*beautify*), membuat kartun, atau mengubah bentuk mata, hidung, mulut, pipi, ekspresi, warna kulit, gaya rambut, maupun pakaian asli anak dari foto terlampir. Gunakan wajah asli 100% identik dengan foto.
2. **Penyelarasan Cahaya & Warna (*Ambient Harmonization*):**
   - Sesuaikan *exposure*, kontras, dan suhu warna foto sedikit hangat/pastel agar menyatu dengan latar krem-langit.
   - Beri *subtle pastel rim light* di tepi tubuh sesuai sumber cahaya utama poster (mis. cahaya matahari pagi/kuning lembut).
3. **Penempatan Sesuai Pose (*Pose-Aware Integration*):**
   - Pose **duduk**: letakkan duduk di atas awan empuk, bulan sabit, atau tepi bingkai kartu atas dengan kaki sedikit menjuntai ke depan.
   - Pose **berdiri**: tempatkan di padang rumput/jalan adegan (atau di tengah poster untuk diagram bagian tubuh) lengkap dengan **bayangan kontak halus** (*soft ambient contact shadow*) tepat di bawah sepatu.
   - Pose **close-up / tertawa**: masukkan ke balon udara, bingkai kayu/ranting, atau kartu Polaroid miring yang dihiasi daun/bintang.
4. **Kedalaman Layer (*Overlap & Depth*):**
   - Selipkan sedikit elemen ilustrasi di **depan** maupun **belakang** foto (contoh: ujung awan di bawah kaki, ranting/daun memeluk tepi bingkai, sparkle kecil di sekitar bahu) agar foto terasa hidup di dalam dunia poster.
5. **Skala & Kesopanan Visual:**
   - Jaga ukuran foto tetap seimbang (pendamping hero di header/sudut/bawah), **jangan menutupi teks atau ikon edukasi**.
   - *Fallback tanpa foto:* hapus banner nama (jika tidak diberikan) dan ganti slot foto dengan maskot kartun hewan/anak ramah yang senada.

## 6 Archetype Tata Letak (Optimal untuk A3 Portrait)

| Archetype | Cocok Untuk | Pola Layout |
| --- | --- | --- |
| **1. Grid Kartu** | Alfabet, hewan, benda sekitar, bentuk & warna, buah/sayur, profesi | 5×5 (+1 tengah) untuk A–Z; 4×4 untuk 16 item; 3×3 (+ baris palet warna di bawah) untuk 9 bentuk |
| **2. Kartu 2 Kolom Lebar** | Angka & berhitung, pecahan, nilai tempat | 2 kolom × 8 baris kartu horizontal; angka & teks di kiri, jumlah ikon/visualisasi di kanan |
| **3. Urutan Bernomor** | Gerakan sholat, tata cara wudhu, rukun iman/islam, doa harian | 2 kolom kartu membulat dengan badge lingkaran bernomor (1, 2, 3, ...) di sudut kartu |
| **4. Banner Baris Horizontal** | Waktu sholat, rutinitas harian, jadwal makan/belajar | 5 baris kartu panjang; ilustrasi suasana + jam di kiri, judul & kapsul info (mis. jumlah rakaat) di kanan |
| **5. Adegan Berlapis** | Transportasi, habitat hewan, lapisan bumi/langit | 3 zona adegan horizontal menyatu (mis. Udara, Darat, Laut) dengan objek dan label langsung di dalam adegan |
| **6. Diagram Berlabel Foto** | Bagian tubuh, pakaian, anggota wajah | Foto full-body anak di tengah, garis putus-putus (*dashed callout*) mengarah ke kapsul label kiri & kanan |

## Sumber & Rujukan Materi

Penyusunan dan validasi materi edukasi anak (bahasa ramah balita/PAUD, nilai karakter, dan topik stimulasi usia dini) merujuk pada portal resmi:

- **PAUDPEDIA — Direktorat PAUD, Kemendikdasmen RI:** [https://paudpedia.kemendikdasmen.go.id/](https://paudpedia.kemendikdasmen.go.id/)
  - Kanal yang relevan sebagai inspirasi materi: *Galeri Ceria* (Ruang Cerita, Ruang Bernyanyi, Ruang Baca, Ruang Bermain) serta artikel/panduan karakter dan stimulasi anak usia dini (misalnya program *7 Kebiasaan Anak Indonesia Hebat*).
- **Rumah Pendidikan — Materi Sumber Belajar Jenjang PAUD (Kemendikdasmen RI):** [https://pusatinformasi.rumahpendidikan.kemendikdasmen.go.id/hc/id/articles/52341540917401-Materi-Sumber-Belajar-Jenjang-Pendidikan-Anak-Usia-Dini-PAUD](https://pusatinformasi.rumahpendidikan.kemendikdasmen.go.id/hc/id/articles/52341540917401-Materi-Sumber-Belajar-Jenjang-Pendidikan-Anak-Usia-Dini-PAUD)
  - Katalog terstruktur **469 materi resmi** (judul, usia, elemen, subelemen, tema, dan tautan ke `murid.kemendikdasmen.go.id`) tersedia di [`referensi/materi-paud.json`](referensi/materi-paud.json).

#### Peta Kurikulum PAUD Resmi (Hasil Olahan `referensi/materi-paud.json`)

| Dimensi | Kategori & Jumlah Materi |
| --- | --- |
| **Kelompok Usia** | `0–2 Tahun` *(rujukan STPPA: 0–3, 3–6, 6–9, 9–12, 12–18, 18–24 bln)* · `3–4 Tahun` (71) · `4–5 Tahun` (189) · `5–6 Tahun` (209) |
| **Elemen CP PAUD** | Nilai Agama & Budi Pekerti (127) · Jati Diri (144) · Dasar-dasar Literasi, Matematika, Sains, Teknologi, Rekayasa, & Seni / STEAM (198) |
| **6 Tema Utama** | Makhluk Ciptaan Tuhan (133) · Diri Sendiri (110) · Lingkungan (64) · Indonesia Negeriku (58) · Pekerjaan (54) · Makanan dan Minuman (48) *(+2 literasi awal)* |

> Catatan: Gunakan sebagai rujukan substansi dan bahasa yang sesuai tahap perkembangan anak; jangan mengklaim poster sebagai produk resmi Kemendikdasmen dan jangan memakai logo instansi tanpa izin.

## Alur Kerja Saat Membuat Poster

1. Jika pengguna belum memilih materi → tampilkan **List Materi** di Langkah 0.
2. Setelah materi dipilih → validasi isi edukasi (ejaan ID/EN, urutan A–Z lengkap 26, urutan ibadah benar, jumlah ikon cocok dengan angka).
3. Susun prompt generator gambar lengkap dengan **ukuran A3 portrait** dan **blok Alat Ajaib Integrasi Foto** (jika ada foto). Jika tool pembuat gambar tersedia di sesi pengguna, langsung buat gambarnya; jika tidak, berikan prompt siap salin.

## Template Prompt Generator Gambar (A3 Portrait)

```text
Create a print-ready A3 portrait (297 x 420 mm, aspect ratio 1:1.414 / ~3508 x 4961 px equivalent) personalized kids' educational poster in Indonesian [optional: bilingual Indonesian & English]. Leave a clean safe print margin around all edges.

TITLE & HEADER:
- Main title at the top in chunky rounded playful display font with white sticker outline and soft shadow: "[JUDUL POSTER]"
- [Optional subtitle]: "[SUBJUDUL]"
- [Optional name banner]: Yellow ribbon banner right below the title reading "[NAMA ANAK]"
- Decorative top accents: soft bunting flags, clouds, tiny golden stars, sparkles, [theme props, e.g., rainbow / jungle leaves / hanging lanterns & distant pastel mosque silhouette].

MAGIC PHOTO INTEGRATION (Seamless Blending — omit if no photo provided):
- CRITICAL — DO NOT ALTER THE FACE: Use the exact, unmodified face of the child from the provided photo(s) 100% identically. Do NOT redraw, cartoonize, beautify, smooth, age, or reshape eyes, nose, mouth, cheeks, smile, expression, skin tone, hair, or outfit.
- Extract the subject cleanly from the provided child photo(s) with smooth hair/edge masking and a thin soft white die-cut sticker outline.
- Harmonize photo lighting, exposure, and color temperature slightly warmer/pastel so it blends naturally with the storybook background, with subtle matching rim light and soft ambient contact shadows.
- Place each pose naturally into the scene with layered depth: [e.g., sitting on soft clouds with feet dangling / standing on grass with soft shadow under shoes / framed in a tilted Polaroid or vine frame], with small foreground clouds, leaves, or sparkles overlapping the edges slightly. Never cover any educational text or icons.

LAYOUT — [NAMA ARCHETYPE]:
- Background: warm cream-to-soft-sky-blue pastel gradient with [soft meadow grass & tiny flowers / layered sky-road-sea scenery] at the bottom.
- [Specify grid/rows/zones carefully, e.g., 4 columns x 4 rows of rounded pastel cards rotating soft coral, peach, butter yellow, mint, sky blue, lavender, blush pink, and teal with thin white borders and soft shadows].

ITEMS (exact text, correct spelling, one clear cute illustration per item):
1. "[LABEL 1]" [optional: "(ENGLISH 1)"] — [deskripsi ilustrasi singkat]
2. "[LABEL 2]" [optional: "(ENGLISH 2)"] — [deskripsi ilustrasi singkat]
...

STYLE & QUALITY:
- Cute storybook children's illustration, soft rounded dark-brown outlines, flat-pastel gentle shading, joyful uncluttered composition, generous padding.
- Crisp, highly legible rounded uppercase sans-serif typography suitable for wall printing at A3 size. Zero typos, zero duplicate items, zero watermarks.
```

## Checklist Kualitas Sebelum Diserahkan

- [ ] Format sudah **A3 portrait (`297 × 420 mm`, rasio `1:1.414`)** dengan margin aman cetak.
- [ ] Jumlah item, urutan angka/huruf/langkah, dan kecocokan ikon dengan teks sudah benar 100%.
- [ ] Tidak ada salah ketik (*typo*) pada teks Bahasa Indonesia maupun Inggris.
- [ ] Jika memakai foto anak: **wajah asli 100% tidak diubah/dikartunkan**, tepi bersih, warna & cahaya menyatu, pose sesuai tempat, ada bayangan/overlap natural, serta pakaian asli tetap akurat.
- [ ] Kontras teks jelas di atas kartu pastel dan tidak tertutup dekorasi maupun foto.
