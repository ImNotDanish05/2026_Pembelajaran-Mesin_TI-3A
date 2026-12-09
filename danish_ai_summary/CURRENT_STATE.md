# Current State
Updated: 2026-12-09

## Goal in Progress
Menyiapkan dan melatih `Week_15/Program_Jupyter/Single_Layer_Perceptron_(SLP)-untuk_kasus_Regresi.ipynb` (hanya SLP Regresi pada dataset Real Estate Valuation `N=414`), lalu menyusun laporan jurnal format SINTA 3 seperti Week 14 berdasarkan bukti eksekusi nyata.

## Done So Far
- **Week 15 (Referensi `.docx` -> `.md`):** Seluruh 5 file di `Week_15/referensi/` telah dikonversi ke Markdown beserta gambar (`images/`).
- **Week 15 (Notebook SLP Regresi):** `Week_15/Program_Jupyter/Single_Layer_Perceptron_(SLP)-untuk_kasus_Regresi.ipynb` diperbarui dari 3 cell menjadi **17 cell** (seluruh cell Python lolos `ast.parse`) berdasarkan pedoman modul `03A` & `03B`:
  - EDA (`N=414`, drop `No`, cek missing/duplikat, statistik deskriptif, heatmap korelasi Pearson & distribusi `Y` -> `fig01`).
  - Split anti-leakage `64% Train (264) / 16% Val (67) / 20% Test (83)` dengan `StandardScaler` fit hanya pada `Train`.
  - Arsitektur SLP Regresi Keras (`Input(6)` -> `Dense(1, activation='linear')`, loss `mse`) dengan 4 konfigurasi optimasi (`SLP-BatchGD`, `SLP-SGD`, `SLP-Adam lr=0.001`, `SLP-Adam lr=0.01`) + `EarlyStopping(patience=25)`.
  - Kurva konvergensi `loss` vs `val_loss` (`fig02`), ekstraksi bobot & bias + persamaan skala asli, tabel evaluasi Validation & Testing (`MAE, MSE, RMSE, R2`), 10 sampel prediksi uji, diagnostik regresi (Actual vs Predicted, Residual plot, Q-Q plot `fig03`, histogram residual `fig04`), dan `10-Fold Cross-Validation` anti-leakage (`validation_split=0.15` internal fold, `fig05`, export CSV & PNG 300 DPI ke `output_slp/`).

## Exactly Where I Stopped
Kode notebook `Single_Layer_Perceptron_(SLP)-untuk_kasus_Regresi.ipynb` selesai disusun dan siap dijalankan user di Google Colab (karena paket `numpy`, `pandas`, `sklearn`, `tensorflow` tidak terpasang secara lokal).

## Next Steps (in order)
1. User push/buka notebook di Google Colab, jalankan **Run all**, lalu simpan/unduh `.ipynb` yang sudah terisi output eksekusi ke repo lokal.
2. AI menginspeksi seluruh output & gambar hasil eksekusi nyata, mencari & memverifikasi daftar pustaka (`HTTP 200 OK`), lalu menyusun laporan jurnal format SINTA 3 (`.md` + `.docx`) seperti Week 14.

## Half-Done / Uncommitted Changes
- `Week_15/Program_Jupyter/Single_Layer_Perceptron_(SLP)-untuk_kasus_Regresi.ipynb` (belum dijalankan di Colab; `outputs: []` pada cell baru).

## Findings So Far
- Dataset `Week_15/data/Regresi-Real_estate_valuation_data_set.xlsx`: 414 baris data (`415` baris termasuk header), kolom `No`, `X1`–`X6`, target `Y`.
- Paket lokal Linux: `numpy`, `pandas`, `sklearn`, `tensorflow`, `scipy`, `matplotlib` tidak terpasang; hanya `openpyxl` & `.python_packages` (`python-docx`, `lxml`).

## Tried and Failed (don't repeat)
- Tidak ada.

## Open Questions / Waiting on the User
- Menunggu hasil eksekusi notebook dari Google Colab untuk penyusunan laporan.

## How to Verify
- Di Google Colab: jalankan semua cell pada `Week_15/Program_Jupyter/Single_Layer_Perceptron_(SLP)-untuk_kasus_Regresi.ipynb` dan pastikan folder `output_slp/` berisi 5 PNG & 6 CSV serta seluruh tabel/grafik muncul di output notebook.
