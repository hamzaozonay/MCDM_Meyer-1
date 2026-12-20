# MCDM_Meyer-1 — Meta-Sezgisel Algoritmaların Başarı Ölçütlerinin Ağırlıklandırılması — Meyer-1 Modeli

[![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hamzaozonay/MCDM_Meyer-1/blob/main/Meyer1.ipynb) — 24 yöntemin tamamını içeren `Meyer1.ipynb`'yi tarayıcıda çalıştırın (Google hesabı gerekir).

[![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hamzaozonay/MCDM_Meyer-1/blob/main/Meyer1_Poster.ipynb) — yalnızca posterdeki 6 yöntem (`Meyer1_Poster.ipynb`).

Ankara Üniversitesi Fen Fakültesi İstatistik Bölümü · **İST451 Özel Konu Dersi** poster çalışmasının kodları.

Doğrusal olmayan regresyonda meta-sezgisel algoritmalar RMSE, MAE, MAPE, R² ve çalışma süresi ile karşılaştırılır. Bu depoda, **Meyer-1 modeli** için 11 algoritmanın bu beş başarı ölçütü Çok Kriterli Karar Verme (ÇKKV) yöntemleriyle ağırlıklandırılmaktadır.

## Model

$$Y=\frac{\beta_1\beta_3 x_1}{1+\beta_1 x_1+\beta_2 x_2}+\varepsilon$$

- **Alternatifler (n = 11):** ACOR, BA, CSA, DE, FPA, GA, GWO, HS, JA, PSO, TLO
- **Kriterler (m = 5):** RMSE, MAE, MAPE, Süre (maliyet) ve R² (fayda)
- **Uzman önem sırası:** MAPE > MAE > RMSE > R² > Süre, önem oranları ϖ = (1, 2, 3, 5, 7)

## Dosyalar

| Dosya | İçerik |
|---|---|
| `Meyer1.ipynb` | (web sürümü: https://hamzaozonay.github.io/MCDM_Meyer-1/tum/) 24 ağırlıklandırma yöntemi (8 nesnel, 9 öznel, 7 hibrit) ve posterdeki SOWIA (BWM+CRITIC); normalize karar matrisleri, grafikler ve yorumlar |
| `Meyer1_Poster.ipynb` | Yalnızca posterdeki 6 yöntem: CRITIC, PSI, CILOS, BWM, LBWA, SOWIA (BWM+CRITIC) · web sürümü: https://hamzaozonay.github.io/MCDM_Meyer-1/ |
| `Meyer_Veri.csv` | Karar matrisi: 11 algoritmanın başarı ölçütleri (posterdeki Çizelge 3) |

## Posterde kullanılan yöntemler

| Grup | Yöntem | Not defterlerindeki başlık |
|---|---|---|
| Nesnel | CRITIC, PSI, CILOS | CRITIC · Nesnel, PSI · Nesnel, CILOS · Nesnel |
| Öznel | BWM, LBWA | BWM · Öznel, LBWA · Öznel |
| Hibrit | SOWIA (BWM + CRITIC, α = 0.5; eşik α* ≈ 0.55) | SOWIA (BWM+CRITIC) · Hibrit |

`Meyer1.ipynb`'de posterde yer almayan diğer yöntemler de (MEREC, Entropi, PCA, SD, SV, DEMATEL, FUCOM, AHP, ROC, SMART, SWARA, PIPRECIA, IDOCRIW …) karşılaştırma için bulunmaktadır.

## Çalıştırma

```bash
pip install numpy pandas matplotlib scipy jupyter
jupyter notebook Meyer1.ipynb          # 24 yöntem
jupyter notebook Meyer1_Poster.ipynb   # posterdeki 6 yöntem
```

`Meyer_Veri.csv` not defteriyle aynı klasörde değilse defterler veriyi bu depodan okur. Not defteri kriter yönlerini ve öznel yargıları sorar; Enter'a basmak varsayılan değerleri (yukarıdaki sıra ve oranlar) kabul eder.

## Veri kaynağı

Algoritma sonuçları, aynı veri setlerinin kullanıldığı tez çalışmasından alınmıştır.

## Ekip

Efe Burak IŞIKSOY · Caner ŞAHİN · Muhammed Hamza ÖZONAY
Danışman: Prof. Dr. Özlem TÜRKŞEN
