<a id="top"></a>

# Breast Cancer Classification — Neural Network from Scratch (NumPy)

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-From%20Scratch-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Accuracy](https://img.shields.io/badge/Test%20Accuracy-~96.5%25-brightgreen)

> 🇬🇧 **English** | [🇹🇷 Türkçe](#-türkçe)

## Overview

This project implements a fully connected neural network **completely from scratch using NumPy** to classify breast cancer tumors as **benign (0)** or **malignant (1)** from 30 numerical cell-nucleus features. No high-level ML frameworks (TensorFlow, PyTorch, or scikit-learn) are used — forward propagation, backpropagation, loss computation, and gradient descent are all manually implemented.

## Model Architecture

- **Input Layer:** 30 numerical features
- **Hidden Layer:** 16 neurons (`Sigmoid` activation)
- **Output Layer:** 1 neuron (`Sigmoid` activation)

## Implementation Details

Built using only `numpy`, `pandas`, and `matplotlib`:
- Data preprocessing (cleaning & normalization)
- Train / Test split (`80% / 20%`)
- Forward propagation & Sigmoid activations
- Binary Cross-Entropy loss function
- Manual backpropagation (chain rule)
- Gradient Descent optimization

## Performance & Visualizations

- **Test Accuracy:** `~96.5%`
- Consistent loss reduction across training epochs
- Included visualizations: loss curve, confusion matrix, data distribution plots, prediction vs. actual chart, weight matrix heatmaps, and hidden layer activations.

## Dataset

- **Name:** Breast Cancer Wisconsin (Diagnostic) — included as `data.csv`
- **Samples:** `569`
- **Features:** `30` numerical features
- **Target:** Diagnosis (`Benign` / `Malignant`)

## How to Run

```bash
git clone https://github.com/sytali0/Breast-Cancer-Wisconsin-Diagnostic-.git
cd Breast-Cancer-Wisconsin-Diagnostic-
pip install numpy pandas matplotlib jupyter
jupyter notebook BreastCancers.ipynb
```

## Key Learning Outcomes

- Internal mechanics of feed-forward neural networks
- Exact derivation and coding of forward and backward propagation
- Manual gradient computation without autograd frameworks

---

## 🇹🇷 Türkçe

[⬆️ Back to English / İngilizce'ye Dön](#top)

### Genel Bakış

Bu proje, meme kanseri tümörlerini hücre çekirdeğinden çıkarılan 30 sayısal özelliğe göre **iyi huylu (0)** veya **kötü huylu (1)** olarak sınıflandırmak için **tamamen sıfırdan (NumPy ile)** geliştirilmiş tam bağlantılı bir yapay sinir ağı içerir. TensorFlow, PyTorch veya scikit-learn gibi üst düzey kütüphaneler kullanılmamış; ileri yayılım (forward propagation), geri yayılım (backpropagation), kayıp fonksiyonu ve gradyan inişi (gradient descent) elle kodlanmıştır.

### Model Mimarisi
- **Giriş Katmanı:** 30 özellik
- **Gizli Katman:** 16 nöron (`Sigmoid` aktivasyonu)
- **Çıkış Katmanı:** 1 nöron (`Sigmoid` aktivasyonu)

### Uygulama Detayları
Yalnızca `numpy`, `pandas` ve `matplotlib` kullanılarak:
- Veri ön işleme (temizleme ve normalizasyon)
- Eğitim / Test bölmesi (`%80 / %20`)
- İleri yayılım ve Sigmoid aktivasyonu
- İkili Çapraz Entropi (Binary Cross-Entropy) kayıp fonksiyonu
- Zincir kuralıyla manuel geri yayılım (backpropagation) ve Gradient Descent

### Performans ve Görselleştirmeler
- **Test Doğruluğu:** `~%96.5`
- **Görseller:** Kayıp eğrisi, karmaşıklık matrisi (confusion matrix), veri dağılım grafikleri, tahmin vs. gerçek değer grafiği, ağırlık matrisi ısı haritaları (heatmaps) ve gizli katman aktivasyonları.

### Veri Seti ve Çalıştırma
- **Veri Seti:** Breast Cancer Wisconsin (Diagnostic) — `data.csv` (`569` örnek, `30` sayısal özellik)
```bash
git clone https://github.com/sytali0/Breast-Cancer-Wisconsin-Diagnostic-.git
cd Breast-Cancer-Wisconsin-Diagnostic-
pip install numpy pandas matplotlib jupyter
jupyter notebook BreastCancers.ipynb
```
