---
name: poster-edukasi-anak
description: Merancang dan menghasilkan prompt atau layout poster edukasi anak bergaya pastel ceria (bisa dipersonalisasi dengan nama & foto anak). Gunakan saat pengguna meminta poster edukasi anak, poster balita/PAUD, flashcard dinding, poster islami anak, atau prompt image generation untuk poster belajar anak.
---

# Poster Edukasi Anak

Skill ini membantu merancang **poster edukasi anak vertikal (9:16)** yang hangat, mudah dibaca balita/PAUD, dan bisa dipersonalisasi dengan **nama & foto anak**.

## Kapan Menggunakan Skill Ini

- Membuat prompt untuk generator gambar (Nano Banana / Gemini Image / Midjourney / DALL-E / Ideogram / Canva AI).
- Menyusun konsep, daftar item, teks dwibahasa (ID/EN), dan tata letak poster edukasi anak.
- Membuat seri poster dengan gaya visual yang konsisten untuk tema baru (misalnya buah & sayur, profesi, tata surya, doa harian, hijaiyah, atau emosi).

## DNA Visual (Wajib Dijaga agar Konsisten)

1. **Rasio & Resolusi**
   - Default portrait **9:16** (contoh ukuran cetak tajam: `1530 × 2720 px`; variasi grid angka `3:5` / `1568 × 2613 px`).
   - Aman untuk cetak dinding vertikal, wallpaper HP, dan Story.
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
   - **Label item:** huruf kapital sans-serif membulat yang kontras dan mudah terbaca dari jauh.
   - **Mode dwibahasa (opsional):** Bahasa Indonesia tebal di atas, Bahasa Inggris lebih kecil di bawah atau dalam tanda kurung (contoh: `SINGA (LION)`, `SATU / ONE`).
6. **Personalisasi Anak (Opsional)**
   - Sisipkan foto asli anak dengan gaya potongan stiker (*white sticker outline*) atau ditempatkan natural (duduk di awan/bulan sabit, naik balon udara, di bingkai Polaroid/kayu, atau berdiri penuh untuk poster bagian tubuh).
   - Jika pengguna tidak memberi foto/nama, hapus banner nama dan ganti slot foto dengan maskot hewan/karakter anak kartun yang senada.

## 6 Archetype Tata Letak (Pilih yang Paling Cocok)

| Archetype | Cocok Untuk | Pola Layout |
| --- | --- | --- |
| **1. Grid Kartu** | Alfabet, hewan, benda sekitar, bentuk & warna, buah/sayur, profesi | 5×5 (+1 tengah) untuk A–Z; 4×4 untuk 16 item; 3×3 (+ baris palet warna di bawah) untuk 9 bentuk |
| **2. Kartu 2 Kolom Lebar** | Angka & berhitung, pecahan, nilai tempat | 2 kolom × 8 baris kartu horizontal; angka & teks di kiri, jumlah ikon/visualisasi di kanan |
| **3. Urutan Bernomor** | Gerakan sholat, tata cara wudhu, rukun iman/islam, langkah kebiasaan baik | 2 kolom kartu membulat dengan badge lingkaran bernomor (1, 2, 3, ...) di sudut kartu |
| **4. Banner Baris Horizontal** | Waktu sholat, rutinitas harian, jadwal makan/belajar | 5 baris kartu panjang; ilustrasi suasana + jam di kiri, judul & kapsul info (mis. jumlah rakaat) di kanan |
| **5. Adegan Berlapis** | Transportasi, habitat hewan, lapisan bumi/langit | 3 zona adegan horizontal menyatu (mis. Udara, Darat, Laut) dengan objek dan label langsung di dalam adegan |
| **6. Diagram Berlabel Foto** | Bagian tubuh, pakaian, anggota wajah | Foto full-body anak di tengah, garis putus-putus (*dashed callout*) mengarah ke kapsul label kiri & kanan |

## Alur Kerja Saat Diminta Membuat Poster

1. **Kumpulkan parameter inti** (tanyakan singkat hanya jika belum jelas; kalau pengguna sudah jelas, langsung kerjakan):
   - Topik / materi poster (dan daftar item jika spesifik).
   - Bahasa: `ID` saja atau dwibahasa `ID + EN`.
   - Personalisasi: nama anak dan apakah memakai foto asli (ya/tidak).
   - Archetype layout (otomatis pilih dari tabel di atas bila tidak disebutkan).
   - Output yang diinginkan: prompt generator gambar siap pakai, atau pembuatan gambar langsung (jika tool image generation tersedia).
2. **Validasi isi edukasi** sebelum membuat prompt:
   - Pastikan ejaan Bahasa Indonesia & Inggris benar, ramah anak, dan sesuai urutan (mis. huruf A–Z lengkap 26, urutan wudhu/sholat tidak tertukar, jumlah ikon sesuai angka).
   - Untuk poster islami, sesuaikan dekorasi (lentera, siluet masjid lembut, bulan sabit, padang rumput berbunga) dan pastikan ilustrasi sopan & akurat.
3. **Hasilkan prompt yang presisi** menggunakan template di bawah ini. Jika pengguna memiliki gambar referensi lokal, sarankan melampirkan **1 gambar referensi gaya** dan **foto anak** (bila dipersonalisasi) ke generator gambar.

## Template Prompt Generator Gambar

```text
Create a vertical 9:16 personalized kids' educational poster in Indonesian [optional: bilingual Indonesian & English].

TITLE & HEADER:
- Main title at the top in chunky rounded playful display font with white sticker outline and soft shadow: "[JUDUL POSTER]"
- [Optional subtitle]: "[SUBJUDUL]"
- [Optional name banner]: Yellow ribbon banner right below the title reading "[NAMA ANAK]"
- Decorative top accents: soft bunting flags, clouds, tiny golden stars, sparkles, [theme props, e.g., rainbow / jungle leaves / hanging lanterns & distant pastel mosque silhouette].

PERSONALIZATION:
- Include cute cutouts of the provided child photo(s) with clean sticker edges, placed naturally [e.g., sitting on soft clouds / standing on grass / inside wooden frames]. Preserve the child's face and outfit accurately. (Omit if no photo is provided.)

LAYOUT — [NAMA ARCHETYPE]:
- Background: warm cream-to-soft-sky-blue pastel gradient with [soft meadow grass & tiny flowers / layered sky-road-sea scenery] at the bottom.
- [Specify grid/rows/zones carefully, e.g., 4 columns x 4 rows of rounded pastel cards rotating soft coral, peach, butter yellow, mint, sky blue, lavender, blush pink, and teal with thin white borders and soft shadows].

ITEMS (exact text, correct spelling, one clear cute illustration per item):
1. "[LABEL 1]" [optional: "(ENGLISH 1)"] — [deskripsi ilustrasi singkat]
2. "[LABEL 2]" [optional: "(ENGLISH 2)"] — [deskripsi ilustrasi singkat]
...

STYLE & QUALITY:
- Cute storybook children's illustration, soft rounded dark-brown outlines, flat-pastel gentle shading, joyful uncluttered composition, generous padding.
- Crisp, highly legible rounded uppercase sans-serif typography. Zero typos, zero duplicate items, zero watermarks.
```

## Checklist Kualitas Sebelum Diserahkan

- [ ] Jumlah item, urutan angka/huruf/langkah, dan kecocokan ikon dengan teks sudah benar 100%.
- [ ] Tidak ada salah ketik (*typo*) pada teks Bahasa Indonesia maupun Inggris.
- [ ] Kontras teks cukup jelas di atas kartu pastel untuk dibaca anak.
- [ ] Rasio portrait `9:16` dengan margin aman di tepi (tidak terpotong saat dicetak atau dipasang jadi wallpaper).
- [ ] Dekorasi mendukung tema dan tidak menutupi label edukasi utama.
