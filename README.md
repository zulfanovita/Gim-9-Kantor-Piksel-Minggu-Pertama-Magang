# Kantor Piksel (Gim 9 Track B)

Kantor Piksel: Minggu Pertama Magang. Gim edukasi klik area bergaya pixel art tentang etika chat, email, dan rapat daring untuk pekerja pemula. Dibuat dengan HTML, CSS, dan JavaScript tanpa framework.

## Alur Gim

1. **Menu Utama** (`menu`): Mulai dan Cara Bermain.
2. **Adegan Pembukaan** (`intro`, `askName`, `greet`): Senin pagi di Studio Arunika, isian nama panggilan, sambutan Mbak Sekar. Bisa dilewati dengan tombol Lewati.
3. **Denah Kantor** (`map`): tiga area yang terbuka berurutan.
4. **Level 1: Meja Tim, Senin** (`level1.json`): detektif skenario chat, 6 situasi dengan 3 pilihan.
5. **Level 2: Pojok Email, Rabu** (`level2.json`): susun 2 email (19 kartu) ke 6 bagian email atau Tempat Sampah.
6. **Level 3: Ruang Rapat, Jumat** (`level3.json`): kartu memori etika rapat daring, 6 pasangan.
7. **Adegan Penutup** (`ending`): evaluasi Jumat sore bersama Mbak Sekar.
8. **Modal Selamat dan Permainan Selesai** (`congrats`, `finish`): skor, waktu, lencana, gelar, dan ringkasan aturan komunikasi kerja.

Setiap level diawali briefing dan diakhiri ringkasan hasil.

## Skor, Lencana, dan Gelar

- Jawaban benar +100. Tiga jawaban benar beruntun +50.
- Petunjuk -30, maksimal 2 per level. Jawaban salah tidak mengurangi skor.
- Selesai di bawah target waktu +100 (Level 1 dan 2: 3 menit, Level 3: 2 menit).

| Lencana | Syarat |
| --- | --- |
| Chat Santun | Minimal 5 dari 6 situasi benar pada percobaan pertama |
| Email Rapi | Total kesalahan di dua email paling banyak 2 |
| Rapat Tertib | Semua pasangan ditemukan dengan paling banyak 10 kali membuka pasangan kartu |

| Gelar | Jumlah lencana |
| --- | --- |
| Intern Profesional | 2 atau 3 |
| Intern Berkembang | 1 |
| Perlu Latihan Lagi | 0 |

## Kontrol

Mouse, layar sentuh, dan keyboard.

- Level 1: tombol `1` sampai `3`.
- Level 2: seret kartu, ketuk kartu lalu kolom, atau tombol `1` sampai `7`.
- Level 3: klik atau ketuk dua kartu.
- `Tab` dan `Enter` untuk memilih tombol, `Esc` untuk menutup jendela.

Progres disimpan selama tab browser terbuka.

## Struktur Folder

- `index.html`: kode gim (tampilan, logika, dan font).
- `data/`: isi gim.
  - `game.json`: teks pembukaan, denah, briefing, skor, lencana, gelar, dan penutup.
  - `level1.json`, `level2.json`, `level3.json`: isi tiap level.
- `aset/`: gambar PNG dan audio MP3 berawalan `g9_`.

## Menjalankan di Komputer

Gim harus dibuka lewat server lokal. Klik dua kali `index.html` tidak bisa karena browser memblokir pembacaan file JSON.

1. Pasang ekstensi **Live Server** di VS Code.
2. Buka folder proyek.
3. Klik kanan `index.html`, lalu pilih **Open with Live Server**.


## Deploy

Hubungkan repo ke Vercel dengan Framework Preset **Other**, tanpa perintah build. Setiap `git push` ke branch `main` memperbarui gim secara otomatis.

- **URL Gim (Vercel):** https://gim-9-kantor-piksel-minggu-pertama.vercel.app
- **Peta Fitur (Google Sheets):** https://docs.google.com/spreadsheets/d/1SgxfrIEU9590vJOZ8BRtQqLIjDka1GU2NLx4UD6dwB4/edit?usp=sharing

## Daftar Berkas Audio (`aset/`)

- **BGM (4):** `g9_bgm_kantor.mp3`, `g9_bgm_chat.mp3`, `g9_bgm_email.mp3`, `g9_bgm_rapat.mp3`
- **SFX (8):** `g9_sfx_klik.mp3`, `g9_sfx_benar.mp3`, `g9_sfx_salah.mp3`, `g9_sfx_buka.mp3`, `g9_sfx_kirim.mp3`, `g9_sfx_masuk.mp3`, `g9_sfx_balik.mp3`, `g9_sfx_menang.mp3`
