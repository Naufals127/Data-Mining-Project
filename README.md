# Data-Mining-Project
---
Judul Penelitian: Clustering K-Means dan Gaussian Mixture Model untuk Analisis 
Ketahanan Udara Kota-Kota Besar di Dunia tahun 2021-2023 

Author: Nadia Kaila, Naufal Shalih, Fridania Nisa Calita 

Link Dataset: https://www.google.com/url?q=https%3A%2F%2Fwww.kaggle.com%2Fdatasets%2Fashyou09%2Fglobal-air-quality-and-deforestation-dataset

---
## Gambaran Umum Proyek
Proyek data mining ini mengelompokkan kota-kota besar di dunia berdasarkan kemiripan karakteristik kualitas udaranya pada tahun 2021-2023. Empat kombinasi metode dibandingkan, yaitu PCA + K-Means, PCA + GMM, UMAP + K-Means, dan UMAP + GMM. Model terbaik dipilih berdasarkan Silhouette Score dan Davies-Bouldin Index, lalu digunakan sebagai dasar profil klaster, pemetaan, dan saran kebijakan.

## Dataset: Global Air Quality and Deforestation Dataset (Kaggle)

## Alur Penelitian
1. Baca dan eksplorasi awal dataset	
2. Pre-processing	
3. EDA hasil pre-processing	
4. Feature engineering	
5. Standarisasi data	
6. Dimensionality reduction	
7. Clustering dan penentuan model terbaik
8. Profiling cluster	
9. Global spatio-temporal mapping
10. Analisis spatio-temporal dan kebijakan	

## Tujuan Penelitian
- Mengelompokkan kota-kota besar berdasarkan karakteristik kualitas udara.
- Menentukan kombinasi metode reduksi dimensi dan clustering terbaik.
- Mengidentifikasi karakteristik setiap klaster.
- Menganalisis perubahan klaster kota selama 2021-2023.
- Menyusun saran kebijakan sesuai profil klaster.

## Struktur Repository
```text
├── data/             # Dataset mentah dan hasil pre-processing
├── code/             # Notebook EDA, clustering, dan pemetaan
└── README.md
```

## Lisensi

Proyek ini dikembangkan untuk tujuan pendidikan dan penelitian.
