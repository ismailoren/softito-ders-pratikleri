# Yapay Zeka Muhendisligi - Uygulamali Ders Notlari

Bu proje, universite dersi icin hazirlanmis 25 notebook'luk uygulamali bir yapay zeka egitim setidir. Her klasor kendi konusunu kapsar ve her notebook bagimsiz calistirilabilir.

**Erisim:** Notebook'lari Google Colab'da acin, hucreleri sirayla calistirin. Bagimliliklar Colab ortaminda zaten yuklu gelir.

---

## Klasor Yapisi

| # | Klasor | Konu | Notebook | Aciklama |
|---|--------|------|:--------:|----------|
| 01 | [Python Fundamentals](01_Python_Fundamentals/) | Python temelleri | 2 | Veri tipleri, OOP, MLPipeline ornegi |
| 02 | [Veri Bilimi ve EDA](02_Veri_Bilimi_EDA/) | Pandas, gorsellestirme | 2 | Titanic, Tips, Iris verileriyle EDA |
| 03 | [Klasik ML](03_Klasik_ML/) | Regresyon, siniflandirma | 4 | Linear/Logistic, SVM, XGBoost, Random Forest |
| 04 | [Dogrusal Olmayan ML](04_Dogrusal_Olmayan_ML/) | Polinom, karar sinirlari | 2 | Ridge/Lasso, make_moons/circles |
| 05 | [Denetimsiz Ogrenme](05_Denetimsiz_Ogrenme/) | Kumeleme, boyut indirgeme | 2 | K-Means, DBSCAN, PCA, t-SNE |
| 06 | [Derin Ogrenme Temelleri](06_Derin_Ogrenme_TEMEL/) | Sinir aglari | 1 | NumPy perceptron, PyTorch MNIST |
| 07 | [CNN ve Goruntu Isleme](07_CNN_Goruntu_Isleme/) | Evriimsel sinir aglari | 2 | OpenCV, ResNet18, Grad-CAM |
| 08 | [RNN ve Zaman Serileri](08_RNN_Sekansal_Veri/) | Tekrarlayan sinir aglari | 2 | LSTM/GRU (NumPy), yfinance THYAO |
| 09 | [NLP](09_NLP/) | Dogal dil isleme | 2 | TF-IDF, Word2Vec, Google News RSS |
| 10 | [Transformer](10_Transformer_Attention/) | Attention mekanizmasi | 1 | Self-attention, multi-head, positional encoding |
| 11 | [LLM](11_LLM/) | Buyuk dil modelleri | 2 | Tokenizasyon, Wikipedia SLM, LoRA fine-tuning |
| 12 | [RAG](12_RAG/) | Retrieval-Augmented Gen. | 1 | Chunking, TF-IDF similarity, pipeline |
| 13 | [Bonus Konular](13_Bonus_Konular/) | Anomali, deployement | 2 | Isolation Forest, MLflow, FastAPI, Docker |

**Toplam:** 13 klasor, 25 notebook, 14 README

---

## Hizli Kurulum

```bash
pip install -r requirements.txt
```

## Kullanilan Veri Setleri

| Veri Seti | Kaynak | Kullanim |
|-----------|--------|----------|
| THYAO.IS | yfinance | 5 yillik gercek hisse verisi (RNN tahmini) |
| Wikipedia Turkce | Wikipedia API | AI/ML makaleleri (SLM egitimi) |
| Google News RSS | RSS + BeautifulSoup | Turkce haber basliklari (NLP) |
| MNIST | torchvision | El yazisi rakamlar (sinir aglari) |
| CIFAR-10 | torchvision | Goruntu siniflandirma (CNN) |
| 20 Newsgroups | sklearn | Metin siniflandirma (Transformer) |
| Titanic | seaborn | EDA, eksik veri yonetimi |
| California Housing | sklearn | Regresyon egitimi |
| Breast Cancer | sklearn | Siniflandirma |
| Heart Disease | UCI | Ensemble yontemler |
| Wine | sklearn | Kumeleme, boyut indirgeme |
| Auto MPG | UCI | Polinom regresyon |
| make_moons/circles | sklearn | Dogrusal olmayan siniflandirma |
| Cats vs Dogs | Kaggle (referans) | Goruntu siniflandirma |

## Dosya Yapisi

```
YAPAY_ZEKA_PROJE/
├── 01_Python_Fundamentals/
│   ├── README.md
│   ├── 01_veri_tipleri_operators.ipynb
│   └── 02_oop_siniflar.ipynb
├── 02_Veri_Bilimi_EDA/
│   ├── README.md
│   ├── 01_pandas_veri_analizi.ipynb
│   └── 02_gorsellestirme.ipynb
├── 03_Klasik_ML/
│   ├── README.md
│   ├── 01_lineer_ve_logistik_regresyon.ipynb
│   ├── 02_karar_agaci_random_forest.ipynb
│   ├── 03_knn_naive_bayes_svm.ipynb
│   └── 04_ensemble_yontemler.ipynb
├── 04_Dogrusal_Olmayan_ML/
│   ├── README.md
│   ├── 01_polinom_regresyon.ipynb
│   └── 02_karar_sinuslari.ipynb
├── 05_Denetimsiz_Ogrenme/
│   ├── README.md
│   ├── 01_kumeleme.ipynb
│   └── 02_boyut_indirgeme.ipynb
├── 06_Derin_Ogrenme_TEMEL/
│   ├── README.md
│   └── 01_yapay_sinir_aglari.ipynb
├── 07_CNN_Goruntu_Isleme/
│   ├── README.md
│   ├── 01_goruntu_isleme_temelleri.ipynb
│   └── 02_cnn_siniflandirma.ipynb
├── 08_RNN_Sekansal_Veri/
│   ├── README.md
│   ├── 01_rnn_temelleri.ipynb
│   └── 02_lstm_gru.ipynb
├── 09_NLP/
│   ├── README.md
│   ├── 01_metin_on_isleme.ipynb
│   └── 02_kelime_gomme.ipynb
├── 10_Transformer_Attention/
│   ├── README.md
│   └── 01_self_attention_transformer.ipynb
├── 11_LLM/
│   ├── README.md
│   ├── 01_llm_kavramlari.ipynb
│   └── 02_fine_tuning.ipynb
├── 12_RAG/
│   ├── README.md
│   └── 01_rag_temelleri.ipynb
├── 13_Bonus_Konular/
│   ├── README.md
│   ├── 01_anomali_tespiti.ipynb
│   └── 02_model_deployement_mlflow.ipynb
├── README.md
└── requirements.txt
```
