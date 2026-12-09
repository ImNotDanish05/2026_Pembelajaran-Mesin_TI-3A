# Current State
Updated: 2026-12-09

## Goal in Progress
Tidak ada tugas aktif yang tertunda. Pekerjaan terbaru (Week 15: konversi 5 dokumen `.docx` di `Week_15/referensi/` ke Markdown `.md` beserta ekstraksi seluruh gambar) telah selesai 100%.

## Done So Far
- **Week 15 (Konversi `.docx` ke `.md` pada `Week_15/referensi/`):**
  - Mengonversi seluruh 5 file `.docx` menjadi Markdown GFM dengan preservasi penuh tabel, rumus matematika Unicode (`<m:oMath>`), daftar bernomor/bullet, dan gambar:
    1. `Week_15/referensi/03A-Modul_ANN_SLP_MLP.md` (1.158 baris, 27 tabel, 134 rumus OMML, 8 gambar di `images/03A-Modul_ANN_SLP_MLP/`).
    2. `Week_15/referensi/03B-Latihan_SLP_Regresi.md` (326 baris, 10 tabel, 41 rumus OMML).
    3. `Week_15/referensi/03C-Latihan_SLP_Klasifikasi.md` (240 baris, 7 tabel, 15 rumus OMML).
    4. `Week_15/referensi/03D-Latihan_MLP_Klasifikasi_Epoch_3.md` (628 baris, 24 tabel, 63 rumus OMML, 2 referensi gambar ke `images/03D-Latihan_MLP_Klasifikasi_Epoch_3/image1.png`).
    5. `Week_15/referensi/03E-Latihan_MLP_Regresi_Prediksi_Harga_Rumah.md` (407 baris, 17 tabel, 37 rumus OMML, 2 referensi gambar ke `images/03E-Latihan_MLP_Regresi_Prediksi_Harga_Rumah/image1.png`).

## Exactly Where I Stopped
Seluruh konversi dan audit verifikasi `Week_15/referensi/` selesai 100%. Menunggu arahan pengguna selanjutnya (misalnya terkait `Week_15/data/` atau `Week_15/Program_Jupyter/`).

## Next Steps (in order)
1. Menunggu instruksi pengguna berikutnya untuk materi Week 15 (ANN SLP/MLP).

## Half-Done / Uncommitted Changes
- `Week_15/referensi/*.md` dan `Week_15/referensi/images/` baru dibuat.
- `DANISH_AI_SUMMARY.md`, `danish_ai_summary/CURRENT_STATE.md`, `danish_ai_summary/CHANGELOG.md` diperbarui.

## Findings So Far
- Kelima `.docx` di `Week_15/referensi/` memakai OMML berisi `<m:t>` teks Unicode (bukan fraction/math-tree XML kompleks) dan tabel murni tanpa merge (`gridSpan=0, vMerge=0`).
- `03D` dan `03E` masing-masing menautkan `image1.png` dua kali pada dokumen asli (bagian pengantar & bagian arsitektur).
- `pandoc` tidak terpasang di sistem Linux; konversi dilakukan melalui `zipfile` + `xml.etree.ElementTree` langsung.

## Tried and Failed (don't repeat)
- Mengekstrak media langsung ke satu folder datar `images/` akan menimpa `image1.png` antarfile (`03A`, `03D`, `03E`); gunakan subfolder `images/<nama_file>/`.

## Open Questions / Waiting on the User
- Tidak ada.

## How to Verify
- Periksa jumlah tabel, gambar, dan rumus di `Week_15/referensi/*.md` terhadap `.docx` aslinya via `zipfile` + `xml.etree.ElementTree`.
