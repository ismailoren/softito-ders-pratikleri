# 10 - Transformer ve Attention Mekanizmalari

Gunumuzdeki tum buyuk modellerin (GPT, BERT, LLaMA) arkasindaki mekanizma olan self-attention ve Transformer. NumPy ile hesaplayip, PyTorch ile karsilastirarak derinlesiyoruz.

**Neden onemli:** Transformer mimarisi, modern yapay zekanin temel tasidir. Attention mekanizmasini anlamadan LLM veya Vision Transformer calismak mumkun degildir.

**Dosyalar:**
- `01_self_attention_transformer.ipynb` — Dot-product attention, scaled dot-product, self-attention (Q/K/V), multi-head attention, positional encoding, Transformer encoder, LSTM karsilastirmasi

**Kutuphaneler:** PyTorch, NumPy, scikit-learn
**Veri setleri:** 20 Newsgroups (sklearn), sentetik veriler