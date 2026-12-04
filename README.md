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
| 2 | Tara Jatul Nisa | `[Isi NIM]` | Penyiapan Data |
| 3 | Diona Kesuma Putri | `[Isi NIM]` | Literatur & Penulisan (Pendahuluan) |
| 4 | Selsilia Rahma Fitria | `[Isi NIM]` | Literatur & Penulisan (Metodologi) |
| 5 | Najhi Yatilmahya Asfriza | `[Isi NIM]` | Analisis Hasil, Penulisan & Penyuntingan |

---

## Informasi Dataset

* **Sumber Data Publik:** [Tilapia Fish Fresh and Non-Fresh Species — Kaggle](https://www.kaggle.com/datasets/haripriyasanga/tilapia-fish-fresh-and-non-fresh-species)
* **Lisensi:** `[Isi sesuai keterangan License di halaman dataset Kaggle]`
* **Sitasi Dataset:** H. Sanga, "Tilapia Fish Fresh and Non-Fresh Species," Kaggle, `[Tahun]`. [Daring]. Tersedia: https://www.kaggle.com/datasets/haripriyasanga/tilapia-fish-fresh-and-non-fresh-species
* **Arsip Dataset Final (400 Citra):** `[Tempel tautan Google Drive dataset_final.zip dengan akses Anyone with the link - Viewer]`
* **Jumlah Citra Final (`SEED = 50`):** 400 citra bersih seimbang (hasil pembersihan 110 berkas duplikat MD5 dan 0 citra rusak dari total 5.719 citra mentah):
  * **Fresh:** 200 citra (100 *Eyes*, 100 *Gills*)
  * **NonFresh:** 200 citra (100 *Eyes*, 100 *Gills*)

---

## Struktur Repositori

```text
├── README.md
├── notebook/
│   └── UAS_PCD_Kel3_Notebook.ipynb
├── data/
│   └── metadata.csv
├── hasil/
│   ├── fitur.csv
│   ├── hasil_E1.csv
│   ├── hasil_E2.csv
│   ├── hasil_E3.csv
│   ├── log_eksperimen.csv
│   └── *.png
└── artikel/
    ├── UAS_PCD_Kel3_Artikel.docx
    └── UAS_PCD_Kel3_Artikel.pdf
