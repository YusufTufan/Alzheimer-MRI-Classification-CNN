# MRI Görüntülerinden Derin Öğrenme ile Alzheimer Hastalığı Tespiti

> **Hesaplamalı Sinir Bilimi** ve **Yapay Zeka** kesişiminde bir derin öğrenme projesi — MRI taramalarından Alzheimer hastalığı evrelerini sınıflandırmak için sıfırdan tasarlanmış özel bir Evrişimli Sinir Ağı (CNN) mimarisi.

---

## İçindekiler

- [Proje Hakkında](#proje-hakkında)
- [Veri Seti](#veri-seti)
- [Model Mimarisi](#model-mimarisi)
- [Performans ve Sonuçlar](#performans-ve-sonuçlar)
- [Proje Yapısı](#proje-yapısı)
- [Kurulum ve Kullanım](#kurulum-ve-kullanım)
- [Yazar](#yazar)

---

## Proje Hakkında

Alzheimer hastalığının erken ve doğru tespiti, zamanında klinik müdahale açısından kritik öneme sahiptir. Bu proje, nörogörüntüleme analizine destek sağlamak amacıyla yapısal MRI verileri üzerinde derin öğrenme kullanımını araştırmaktadır.

Önceden eğitilmiş modellere dayanmak yerine, **bilişsel yetişme bozukluğunun farklı evrelerine karşılık gelen ince beyin yapısal değişikliklerini** yakalamak için özel bir CNN mimarisi sıfırdan tasarlanmıştır. Önerilen model; temel bir CNN ve VGG16 transfer öğrenme yaklaşımıyla kıyaslanmış, sınıflandırma doğruluğunda kayda değer iyileştirmeler elde edilmiştir.

---

## Veri Seti

Model, Kaggle üzerindeki [**Best Alzheimer MRI Dataset**](https://www.kaggle.com/datasets/lukechugh/best-alzheimer-mri-dataset-99-accuracy) kullanılarak eğitilmiş ve değerlendirilmiştir.

Veri seti, Alzheimer hastalığının ilerleyişini temsil eden dört sınıfa ayrılmış MRI görüntülerinden oluşmaktadır:

| Sınıf | Açıklama |
|---|---|
| `No Impairment` | Sağlıklı, bilişsel gerileme yok |
| `Very Mild Impairment` | Erken evre bilişsel değişiklikler |
| `Mild Impairment` | Orta düzey bilişsel gerileme |
| `Moderate Impairment` | Belirgin bilişsel bozulma |

> Veri seti boyutu nedeniyle bu repoya **dahil edilmemiştir**. `notebooks/01_veri_indirme_ve_kesif.ipynb` notebook'u çalıştırıldığında `kagglehub` aracılığıyla otomatik olarak indirilir.

---

## Model Mimarisi

`(128 × 128 × 3)` boyutundaki MRI girdilerini işlemek üzere 5 bloklu özel bir CNN geliştirilmiştir.  
**Toplam parametre sayısı: ~4.58M**

| Blok | Bileşenler |
|---|---|
| Blok 1–4 | `Conv2D (3×3)` → `BatchNormalization` → `MaxPooling (2×2)` |
| Blok 5 (Sınıflandırıcı) | `Flatten` → `Dense (256)` → `Dropout (0.5)` → `Softmax (4 sınıf)` |

İç kovaryans kaymasını önlemek ve eğitimi stabilize etmek amacıyla her evrişimsel bloktan sonra Batch Normalization uygulanmıştır.

![Model Mimarisi](images/Alzheimer_CNN_Projesi_mimari.png)

---

## Performans ve Sonuçlar

Önerilen **Gelişmiş CNN**, hem temel CNN'i hem de VGG16 transfer öğrenme yaklaşımını önemli ölçüde geride bırakmıştır:

| Model | Test Doğruluğu |
|---|---|
| **Gelişmiş CNN (Önerilen)** | **%84.83** |
| Temel CNN | %60.67 |
| VGG16 (Transfer Öğrenme) | %53.87 |

![Model Karşılaştırması](images/Yusuf_TUFAN_Uc_Model_Karsilastirma.png)

### Eğitim Geçmişi ve Karmaşıklık Matrisi

Model, 30 epoch boyunca kararlı bir yakınsama sergilemiştir. Karmaşıklık matrisi, özellikle `No Impairment` ile `Very Mild Impairment` sınıflarının ayrımında güçlü bir tahmin performansına işaret etmektedir.

<div align="center">
  <img src="images/output.png" width="48%" />
  <img src="images/output2.png" width="48%" />
</div>

---

## Proje Yapısı

```
Alzheimer_CNN_Projesi/
├── notebooks/
│   ├── 01_veri_indirme_ve_kesif.ipynb    # Veri indirme, keşifsel analiz, ön işleme
│   └── 02_model_egitimi.ipynb            # Model eğitimi ve değerlendirmesi (3 model)
├── images/                               # Sonuç grafikleri ve mimari diyagramı
├── data/                                 # Veri seti (gitignored — otomatik indirilir)
├── requirements.txt
└── README.md
```

---

## Kurulum ve Kullanım

### 1. Repoyu klonlayın

```bash
git clone https://github.com/yourusername/Alzheimer-MRI-Classification-CNN.git
cd Alzheimer-MRI-Classification-CNN
```

### 2. Sanal ortam oluşturun ve bağımlılıkları yükleyin

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

### 3. Kaggle API kimlik bilgilerini yapılandırın

`kaggle.json` API token'ınızı `~/.kaggle/kaggle.json` konumuna yerleştirin (Windows'ta `C:\Users\<kullanıcı>\.kaggle\kaggle.json`).  
Ayrıntılı talimatlar için [Kaggle API belgelerine](https://github.com/Kaggle/kaggle-api#api-credentials) bakınız.

### 4. Notebook'ları sırasıyla çalıştırın

```
notebooks/01_veri_indirme_ve_kesif.ipynb   ← Veri setini indirir, keşifsel analiz yapar
notebooks/02_model_egitimi.ipynb           ← Tüm modelleri eğitir ve değerlendirir
```

---

## Yazar

**Yusuf Tufan**  
Yapay Zeka, Bilgisayarlı Görü ve Hesaplamalı Sinir Bilimi alanlarına ilgi duymaktadır.
---