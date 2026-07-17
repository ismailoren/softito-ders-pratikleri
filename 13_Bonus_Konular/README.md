# 13 - Bonus Konular

Dersin sonunda ele alinan iki onemli konu: anomali tespiti ve model deployement. Anomali tespiti finansta, siber guvenlikte ve uretimde cok kullanilir. Deployement ise her modelin son adimdir.

**Neden onemli:** ML modeli egitmek yetmez, uretimde calistirmak gerekir. MLflow, FastAPI, Docker kombinasyonu endustride standart bir deployement zinciridir.

**Dosyalar:**
- `01_anomali_tespiti.ipynb` — Isolation Forest, One-Class SVM, LOF, DBSCAN ile anomali tespiti ve karsilastirma
- `02_model_deployement_mlflow.ipynb` — MLflow experiment tracking, pickle/joblib, ONNX export, FastAPI serving, Docker containerization

**Kutuphaneler:** scikit-learn, MLflow, NumPy, matplotlib, FastAPI, Docker
**Veri setleri:** Sentetik veri (make_blobs + outlier'lar)