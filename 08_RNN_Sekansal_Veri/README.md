# 08 - RNN ve Zaman Serileri

Tekrarlayan sinir aglari ve zaman serisi tahmini. LSTM ve GRU hucrelerini NumPy ile sirfirdan yazarak iclerindeki kapilarin (gates) nasil calistigini ogreniyorsunuz. Ardindan yfinance ile gercek hisse verisi uzerinde uygulama.

**Neden onemli:** Zaman serisi verileri (borsa, hava durumu, satis tahmini) finansta ve uretimde cok kullanilir. LSTM/GRU hala bu alanda en guclu modellerden biridir.

**Dosyalar:**
- `01_rnn_temelleri.ipynb` — Simple RNN (NumPy'dan sirfirdan), vanishing gradient, PyTorch nn.RNN, bidirectional RNN
- `02_lstm_gru.ipynb` — LSTM/GRU hucreleri (NumPy), THYAO hisse tahmini, early stopping

**Kutuphaneler:** PyTorch, NumPy, yfinance, matplotlib
**Veri setleri:** yfinance ile THYAO.IS (5 yillik gercek hisse), sentetik sinus dalgasi