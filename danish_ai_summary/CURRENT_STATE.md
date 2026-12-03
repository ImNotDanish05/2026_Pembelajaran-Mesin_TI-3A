# Current State
Updated: 2026-12-03

## Goal in Progress
Tidak ada tugas aktif yang tertunda. Pekerjaan terbaru (Week 14: penyusunan artikel jurnal ilmiah SINTA 3 klasifikasi citra CIFAR-100 membandingkan CNN, Random Forest Classifier, dan SVM) telah selesai 100%.

## Done So Far
- **Week 14 (Audit Notebook & Artikel Jurnal SINTA 3 CIFAR-100):**
  - Audit kelengkapan [Week_14/CIFAR-100_MENGGUNAKAN_CNN_1ENSAMBLE_1ALGORITMATUNGGAL.ipynb](file:///home/imnotdanish05/data1/project/kuliah/2026_Pembelajaran-Mesin_TI-3A/Week_14/CIFAR-100_MENGGUNAKAN_CNN_1ENSAMBLE_1ALGORITMATUNGGAL.ipynb) selesai: seluruh algoritma (CNN, Random Forest Classifier, SVM) telah memiliki Tabel Akurasi–Presisi, Confusion Matrix (`100x100`), kurva Macro-Average ROC-AUC, dan 10-Fold Cross-Validation.
  - Ekstraksi 7 figur PNG langsung dari output notebook ke `Week_14/figures/` (`fig01_sample_cifar100.png` s/d `fig07_roc_svm.png`).
  - Audit HTTP langsung terhadap 17 referensi primer (14 mutakhir 2020–2025 = 82,4%, 3 klasik fundamental) seluruhnya merespons `HTTP 200 OK` (bebas 404/403) dan dicatat di `Week_14/DAFTAR_PUSTAKA_CIFAR100.md`.
  - Penyusunan naskah jurnal lengkap 5 Bab (termasuk Bab 4 Hasil dan Pembahasan dengan 3 tabel + 7 gambar) di `Week_14/NASKAH_JURNAL_CIFAR100_SINTA3.md`.
  - Pembuatan dokumen Word 2-kolom standar SINTA 3 / IEEE (`Week_14/Artikel_Jurnal_SINTA3_CIFAR100.docx`, 7 halaman A4) melalui `Week_14/generate_cifar100_paper.py`, telah dikonversi via LibreOffice dan diverifikasi visual seluruh halamannya.

## Exactly Where I Stopped
Seluruh deliverables Week 14 selesai dibuat dan diverifikasi secara visual. Menunggu arahan pengguna selanjutnya jika ada revisi.

## Next Steps (in order)
1. Menyerahkan daftar pustaka teraudit, naskah Markdown, dan file Word `.docx` kepada pengguna.
2. Menunggu masukan revisi bila diperlukan.

## Half-Done / Uncommitted Changes
- `Week_14/figures/`, `Week_14/DAFTAR_PUSTAKA_CIFAR100.md`, `Week_14/NASKAH_JURNAL_CIFAR100_SINTA3.md`, `Week_14/generate_cifar100_paper.py`, `Week_14/Artikel_Jurnal_SINTA3_CIFAR100.docx` baru dibuat.
- `DANISH_AI_SUMMARY.md`, `danish_ai_summary/CURRENT_STATE.md`, `danish_ai_summary/CHANGELOG.md` diperbarui.

## Findings So Far
- **Hasil Notebook `Week_14/CIFAR-100_MENGGUNAKAN_CNN_1ENSAMBLE_1ALGORITMATUNGGAL.ipynb`:**
  - **CNN (5 epoch, 50.000 latih / 10.000 uji RGB 2D):** Hold-out Accuracy = `0.3197` (31,97%), Weighted Precision = `0.3388` (33,88%), Macro-Avg ROC-AUC = `0.93`. 10-Fold CV (`KFold`, subset `5.000`, 3 epoch/fold) = `0.0572 ± 0.0083` (5,72% ± 0,83%).
  - **SVM (RBF, subset `5.000` / `1.000` + PCA 100):** Hold-out Accuracy = `0.1520` (15,20%), Weighted Precision = `0.1765` (17,65%), Macro-Avg ROC-AUC = `0.82`. 10-Fold CV (`StratifiedKFold`, subset `5.000`) = `0.1464 ± 0.0154` (14,64% ± 1,54%).
  - **Random Forest (100 trees, subset `5.000` / `1.000` + PCA 100):** Hold-out Accuracy = `0.1360` (13,60%), Weighted Precision = `0.1347` (13,47%), Macro-Avg ROC-AUC = `0.72`. 10-Fold CV (`StratifiedKFold`, subset `5.000`) = `0.1156 ± 0.0112` (11,56% ± 1,12%).
- **Preferensi Penulis Jurnal (Week 14):** ImNotDanish05 (Penulis Korespondensi, ¹Program Studi D4 Teknologi Rekayasa Komputer, Jurusan Teknik Elektro, Polines) & Setyawan Wibisono (²Jurusan Teknik Elektro, Polines).
- **Environment Lokal:** `matplotlib` tidak terpasang di Python sistem Linux; `.python_packages` berisi `python-docx 1.2.0` & `lxml`; LibreOffice (`HOME=/tmp libreoffice --headless -env:UserInstallation=file:///tmp/lo_profile`) + `pdftoppm` tersedia untuk render & audit visual `.docx`.

## Tried and Failed (don't repeat)
- MDPI (`doi.org/10.3390/...`), JOIV (`10.62527/...`), dan Royal Society (`10.1098/...`) mengembalikan `HTTP 403` pada audit otomatis; JNATIA (`10.24843/...`) & PLOS `0271842` mengembalikan `HTTP 404` — jangan dipakai tanpa verifikasi ulang.

## Open Questions / Waiting on the User
- Tidak ada.

## How to Verify
- Jalankan `python3 Week_14/generate_cifar100_paper.py` → menghasilkan `Week_14/Artikel_Jurnal_SINTA3_CIFAR100.docx`.
- Render PDF/PNG dengan `HOME=/tmp libreoffice --headless -env:UserInstallation=file:///tmp/lo_profile --convert-to pdf` dan `pdftoppm -png -r 150`.
