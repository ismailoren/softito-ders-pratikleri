# 09 - Dogal Dil Isleme (NLP)

Metin verileriyle calismanın temelleri: tokenizasyon, kelime gommeleri, TF-IDF, duygu analizi. Turkce haber basliklari uzerinde gercek zamanli RSS ile veri cekip analiz ediyorsunuz.

**Neden onemli:** Chatbot, sentiment analysis, metin siniflandirma gibi NLP projeleri icin gerekli temeller. Bu notebook'ta Google News RSS ile Turkce haberler cekilmekte.

**Dosyalar:**
- `01_metin_on_isleme.ipynb` — Tokenization, stemming/lemmatization, TF-IDF, N-grams, Google News RSS Turkce haber basliklari, duygu analizi
- `02_kelime_gomme.ipynb` — One-Hot, Word2Vec (Skip-gram/CBOW), GloVe, belge gommeleri

**Kutuphaneler:** NLTK, scikit-learn, gensim, NumPy, requests, BeautifulSoup
**Veri setleri:** Google News RSS Turkce haber basliklari, VADER ile duygu analizi