# 11 - Buyuk Dil Modelleri (LLM)

LLM'lerin temel kavramlari ve fine-tuning islemleri. Tokenizasyon algoritmalari (BPE, WordPiece, Unigram), ornekleme stratejileri, perplexity, BLEU, KV cache, quantization gibi kavramlari hem teorik hem uygulamali gorsunuz.

**Neden onemli:** Endustri artik LLM uzerine insaa ediliyor. Bu notebook'ta Wikipedia API ile Turkce corpus cekip sirfirdan SLM egitiyor, sonra LoRA ile fine-tuning yapiyorsunuz.

**Dosyalar:**
- `01_llm_kavramlari.ipynb` — BPE/WordPiece/Unigram tokenizasyon, temperature/top-k/top-p, perplexity, BLEU, quantization, KV cache, beam search
- `02_fine_tuning.ipynb` — Wikipedia API ile Turkce corpus, karakter tabanli SLM (bigram + LSTM), DistilGPT-2, LoRA (NumPy + PEFT), fine-tuning

**Kutuphaneler:** HuggingFace Transformers, PEFT, Wikipedia API, PyTorch, NumPy
**Veri setleri:** Wikipedia API Turkce (AI/ML makaleleri), DistilGPT-2