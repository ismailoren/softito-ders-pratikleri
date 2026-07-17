# 07 - CNN ve Goruntu Isleme

Bilgisayarli gore temelleri ve evriimsel sinir aglari (CNN) ile goruntu siniflandirma. OpenCV ile goruntu isleme, transfer learning, Grad-CAM ile aciklanabilirlik.

**Neden onemli:** Goruntu verileri uzerinde calisan her model icin gerekli temeller. Transfer learning, endustride gercek zamaninda kullanilan yontemdir.

**Dosyalar:**
- `01_goruntu_isleme_temelleri.ipynb` — OpenCV ile renk uzaylari, filtreleme, esikleme, morfolojik islemler, Haar Cascade yuz tespiti
- `02_cnn_siniflandirma.ipynb` — Custom CNN, ResNet18 transfer learning, Grad-CAM, model save/load

**Kutuphaneler:** OpenCV, PyTorch, torchvision, matplotlib
**Veri setleri:** CIFAR-10 (torchvision), sentetik goruntuler, Haar Cascade test gorselleri