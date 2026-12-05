# UAS_PCD_Kel-5-_Klasifikasi_Ikan_Nila
# Klasifikasi Kesegaran Ikan Nila (*Oreochromis niloticus*) Berbasis Citra Mata dan Insang

Repositori Proyek Tugas Akhir (UAS) Mata Kuliah Pengolahan Citra Digital  
Program Studi Teknologi Informasi, Fakultas Teknik, Universitas Teuku Umar — 2026  
**Dosen Pengampu:** Rivansyah Suhendra, S.Kom., M.T.

---

## Anggota Kelompok 3

| No | Nama | NIM | Peran |
| :-: | :--- | :--- | :--- |
| 1 | Delfian Al Hafiz | 2405903040021 | Ketua Kelompok & Eksperimen |
| 2 | Tara Jatul Nisa | 2405903040095 | Penyiapan Data |
| 3 | Diona Kesuma Putri | 2405903040023 | Literatur & Penulisan (Pendahuluan) |
| 4 | Selsilia Rahma Fitria | 2405903040089 | Literatur & Penulisan (Metodologi) |
| 5 | Najhi Yatilmahya Asfriza | 2405903040062 | Analisis Hasil, Penulisan & Penyuntingan |

---

## Informasi Dataset

* **Sumber Data Publik:** [Tilapia Fish Fresh and Non-Fresh Species — Kaggle](https://www.kaggle.com/datasets/haripriyasanga/tilapia-fish-fresh-and-non-fresh-species)
* **Lisensi:** [CC BY-NC-SA 4.0]
* **Sitasi Dataset:** H. Sanga, "Tilapia Fish Fresh and Non-Fresh Species," Kaggle, 2023. Tersedia: https://www.kaggle.com/datasets/haripriyasanga/tilapia-fish-fresh-and-non-fresh-species
* **Arsip Dataset Final (400 Citra):** [ Google Drive - Dataset Final (400 Citra)](https://drive.google.com/drive/folders/1XFrVOfSh0vewt4isxOq_HAC8iyoQzIKg?usp=drive_link)
* **Jumlah Citra Final (`SEED = 50`):** 400 citra bersih seimbang (hasil pembersihan 110 berkas duplikat MD5 dan 0 citra rusak dari total 5.719 citra mentah):
  * **Fresh:** 200 citra (100 *Eyes*, 100 *Gills*)
  * **NonFresh:** 200 citra (100 *Eyes*, 100 *Gills*)

---

## Struktur Repositori

```text
├── README.md
├── notebook/
│   └── UAS_PCD_Kel<3>_Notebook.ipynb
├── data/
│   └── metadata.csv
├── hasil/
│   ├── eksplorasi_fscore.png
│   ├── eksplorasi_korelasi.png
│   ├── eksplorasi_scatter.png
│   ├── fitur.csv
│   ├── hasil_E1.csv
│   ├── hasil_E2.csv
│   ├── hasil_E2_kelompok_fitur.png
│   ├── hasil_E3.csv
│   ├── hasil_E4_analisis_kesalahan.png
│   ├── hasil_E4_confusion_matrix.png
│   └── hasil_segmentasi_contoh.png
└── artikel/
    ├── UAS_PCD_Kel3_Artikel.docx
    └── UAS_PCD_Kel3_Artikel.pdf
