# Customer Satisfaction and Sentiment Analysis

Analisis kepuasan pelanggan dan sentimen ulasan untuk enam sistem tiket (helpdesk): Zendesk, Zoho Desk, Freshdesk, Jira Service Management, ServiceNow, dan OTRS. Data survei berasal dari periode 1 Oktober – 30 Desember 2024.

![Dashboard Power BI](images/dashboard.png)

## Tujuan

Merangkum hasil survei dalam satu dashboard untuk menjawab:

- Berapa *response rate* survei?
- Seberapa puas pelanggan (CSAT), seberapa mudah sistem digunakan (CES), dan seberapa besar kemauan merekomendasikan (NPS)?
- Bagaimana sentimen ulasan teksnya, dan apakah sejalan dengan rating?

## Tools

Python (pandas, VADER, seaborn, wordcloud) di Google Colab, serta Power BI.

## Metode

1. Konversi `date_of_survey` ke tipe datetime.
2. Ambil responden valid (`overall_rating` terisi): 787 dari 1.462 survei.
3. Hitung metrik:
   - **CSAT** = total `overall_rating` / (responden × 5) × 100%
   - **CES** = total `ease_of_use` / (responden × 5) × 100% (makin tinggi, makin mudah digunakan)
   - **NPS** = % Promoter (9–10) − % Detractor (< 7)
4. Bersihkan teks (spasi ganda, URL, username).
5. Klasifikasi sentimen dengan VADER: positif jika *compound* ≥ 0,05, negatif jika ≤ −0,05, selain itu netral.

## Hasil

| Metrik | Nilai |
|---|---|
| Response rate | 53,83% (787 / 1.462) |
| CSAT | 91,18% (Excellent) |
| CES | 89,48% |
| NPS | 11,94 (Average) |
| Sentimen positif / netral / negatif | 85,64% / 10,80% / 3,56% |

### Per sistem tiket

| Sistem | Responden | CSAT | NPS | Rata-rata skor sentimen |
|---|---:|---:|---:|---:|
| Freshdesk | 197 | 92,08% | 24,37 | 0,62 |
| Jira Service Management | 75 | 91,73% | 8,00 | 0,55 |
| OTRS | 18 | 91,11% | 22,22 | 0,57 |
| Zendesk | 221 | 90,77% | 6,33 | 0,59 |
| Zoho Desk | 249 | 90,76% | 7,23 | 0,53 |
| ServiceNow | 27 | 90,37% | 14,81 | 0,47 |

## Temuan Utama

- **Customer service adalah titik terlemah** dibanding atribut lain: 67,34%, sementara *features* 88,34% dan *value for money* 87,60%.
- **Freshdesk unggul** pada CSAT, NPS, dan rata-rata skor sentimen.
- **Rating dan sentimen teks hampir tidak berkorelasi** (r = 0,10).
- **24 ulasan bertolak belakang** dengan ratingnya: 21 rating ≥ 4 bersentimen negatif, dan 3 rating ≤ 2 bersentimen positif.

## Rekomendasi

1. Tinjau manual 24 ulasan yang tidak selaras dengan ratingnya.
2. Jadikan customer service fokus perbaikan utama.
3. Pelajari ulasan positif Freshdesk sebagai pembanding.
4. Gunakan analisis teks untuk melengkapi metrik berbasis rating.

## Keterbatasan

- Ada nilai di luar skala: 17 nilai `customer_service` (−1 atau 0, skala 1–5) dan 3 nilai `likelihood_to_recommend` (−1 atau 0, skala 1–10). Angka di atas masih menyertakannya. Jika dikeluarkan, skor customer service menjadi 68,88% dan NPS 12,37.
- VADER dirancang untuk bahasa Inggris, sedangkan sebagian ulasan berbahasa lain, sehingga skornya bisa kurang akurat.
- Sampel OTRS (18) dan ServiceNow (27) kecil.

## Struktur Repo

```
├── data/          # data mentah dan data hasil olahan
├── notebooks/     # analisis Python
├── dashboard/     # file Power BI (.pbix)
├── presentation/  # slide presentasi
├── docs/          # jawaban reflection questions
└── images/        # tangkapan layar dashboard
```

## Cara Menjalankan

```bash
pip install -r requirements.txt
jupyter notebook notebooks/customer_satisfaction_sentiment_analysis.ipynb
```

Notebook dibuat di Google Colab. Untuk menjalankannya di komputer sendiri, lewati baris `drive.mount`, lalu ubah `data_path` menjadi `../data/assignment_ticket_system_review.csv` dan `output_path` menjadi `../data/ticket_system_review_final.csv`.

Untuk me-*refresh* dashboard, ubah lokasi sumber data di Power BI (*Transform data → Data source settings*) ke `data/ticket_system_review_final.csv`.

## Penulis

**Fatih Putra Maulana**
