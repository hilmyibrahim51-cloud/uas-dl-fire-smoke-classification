# Catatan lanjutan
## Yang berhasil
- Model usulan (3 Conv + 1 Dense) memperoleh macro-F1 95,87% pada data uji bersih dengan 110.147 parameter.
- Seed dan pengaturan sama untuk semua model.
## Yang gagal atau kurang
- Eksperimen awal tidak menerapkan seed, dan baseline sempat dilatih lanjutan.
- Konvolusi separable (E5) tidak mengungguli konvolusi biasa.
- Gambar Fire tanpa api yang jelas sering diprediksi Normal.
## Keterbatasan
- Hanya duplikat persis yang diperiksa. Train punya 572 duplikat dan 131 gambar validation ada di train.
- Satu seed, satu dataset, tanpa uji data lapangan, waktu inferensi tidak diukur.
## Tiga ide skripsi
1. Audit dan pembersihan near-duplicate (perceptual hash), lalu latih ulang dan bandingkan dampaknya.
2. Uji ketahanan lintas dataset dan kondisi (kabut, awan, senja, citra drone), dengan beberapa seed.
3. Menangani api kecil: resolusi lebih tinggi atau tiling, dan visualisasi Grad-CAM untuk memeriksa dasar keputusan.
