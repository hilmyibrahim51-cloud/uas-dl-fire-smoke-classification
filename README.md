# Konfigurasi Lapisan CNN Ringkas: Klasifikasi Citra Fire / Normal / Smoke
UAS Deep Learning, Muhammad Hilmy Ibrahim (231730042).

DOI: https://doi.org/10.5281/zenodo.25718280

## Cara menjalankan ulang (pelatihan dan evaluasi)
1. Buka https://colab.research.google.com, lalu File > Upload notebook > `UAS_DL_Klasifikasi_Kebakaran_v2.ipynb`.
2. Runtime > Change runtime type > T4 GPU.
3. Runtime > Run all. Dataset diunduh otomatis. Semua hasil diunduh sebagai `hasil_uas.zip`.

Seed: **42**. Epoch maksimum 10, batch 32, ukuran gambar 128x128, early stopping patience 3.
Versi library ada di `requirements.txt` (Python 3.13.18).

## Dataset
EdBianchi/SmokeFire: https://huggingface.co/datasets/EdBianchi/SmokeFire
(train 6060, validation 756, test 759; kelas Fire, Normal, Smoke). Dataset tidak disalin ke repositori ini.

## Hasil (data uji bersih, 593 gambar)
| Model | Parameter | Accuracy | Macro-F1 |
|---|---|---|---|
| E1 baseline | 1.572.995 | 94,27% | 93,33% |
| E2 usulan | 110.147 | 96,46% | 95,87% |
| E3 kurang layer | 28.099 | 94,10% | 93,46% |
| E4 kurang filter | 32.291 | 95,78% | 95,17% |
| E5 separable | 29.091 | 93,76% | 93,00% |

Catatan: 166 dari 759 gambar uji juga ada di train/validation, sehingga dikeluarkan.
Hasil pada 759 gambar ada di `results/rekap_eksperimen.csv`.

## Isi
- `results/` metrik, riwayat epoch, arsitektur, daftar kesalahan
- `plots/` kurva, confusion matrix, contoh kesalahan
- `models/` bobot semua model (terbaik: `E2_usulan.keras`)
- `notebook_awal/` eksperimen awal (tidak dipakai di naskah: seed belum diterapkan)
- `CATATAN_LANJUTAN.md`

Alat bantu AI: Claude (Anthropic) untuk revisi kode, pencarian referensi, penyusunan naskah, dan bahasa.
