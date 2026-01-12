# Neden Tabular Veri İçin CNN Kullandık?

## 🔍 Sorunun Kökeni

Kredi kartı ödeme verisi **tabular (tablo) veri**dir - görsel değil. CNN genellikle **görüntü verileri** için kullanılır. Peki neden CNN kullandık?

---

## ✅ CNN Kullanımının Gerekçeleri

### 1. **Local Feature Interactions (Yerel Özellik Etkileşimleri)**

**Conv1D** ile `kernel_size=3` kullanarak, **komşu özellikler arasındaki ilişkileri** yakalayabiliriz.

**Örnek:**
```
Kredi Kartı Özellikleri:
[X1_PAY_AMT1, X2_PAY_AMT2, X3_PAY_AMT3, X4_BILL_AMT1, ...]
     ↓           ↓           ↓
   [Conv1D window 1]  [Conv1D window 2]  ...
```

**Neden önemli?**
- `PAY_AMT1` (Ödeme Tutarı 1) ile `PAY_AMT2` (Ödeme Tutarı 2) arasında **korelasyon** var
- `BILL_AMT` (Fatura Tutarı) ile `PAY_AMT` (Ödeme Tutarı) arasında **ilişki** var
- Conv1D bu **yerel ilişkileri** otomatik olarak öğrenir

### 2. **Automatic Feature Learning (Otomatik Özellik Öğrenme)**

**Geleneksel ML (XGBoost, Random Forest):**
- Manuel feature engineering gerekir
- Domain knowledge gerektirir

**CNN:**
- **Hierarchical feature learning**: Özellikleri otomatik öğrenir
- **End-to-end learning**: Veriden doğrudan öğrenir
- Özellikler arasındaki **karmaşık non-linear ilişkileri** yakalayabilir

### 3. **Encryption ile Uyumluluk**

**SEAL Homomorphic Encryption** ile:
- CNN'in **convolution operasyonları** homomorphic operations ile uyumlu
- Encrypted data üzerinde de **convolution** yapılabilir (gelecekte)
- **Parameter sharing** encryption overhead'ini azaltabilir

### 4. **Deep Learning Dersi Gereksinimi**

Bu bir **Deep Learning dersi** için final projesi:
- CNN, Deep Learning'in temel mimarilerinden biri
- Tabular veriye adapte etmek, **Deep Learning'in esnekliğini** gösterir
- Farklı veri tiplerine **aynı teknikleri uygulayabilme** yeteneği

---

## ⚠️ CNN'in Tabular Veri İçin Sınırlamaları

### 1. **Özellik Sırası Önemli mi?**

CNN, özelliklerin **sırasına duyarlıdır**. Ama bizim durumumuzda:
- Özellikler **rastgele sıralanmış** olabilir
- **Feature importance** sırasına göre sıralama yapılabilir

### 2. **XGBoost vs CNN Performansı**

**Gerçekçi beklenti:**
- **XGBoost** genellikle tabular veri için **daha iyi performans** verir
- **CNN** ise:
  - Büyük veri setlerinde iyi çalışabilir
  - Encryption ile entegre edilebilir
  - End-to-end learning sağlar

---

## 📊 Bizim Projede CNN Kullanımının Faydaları

### 1. **Feature Interaction Learning**

```
Örnek Pattern:
- Düşük PAY_AMT1 + Yüksek BILL_AMT2 → Risk artışı
- Conv1D bu pattern'i yakalayabilir
```

### 2. **Robust to Encryption**

SEAL encryption ile:
- Şifreli veri üzerinde eğitim yapılırken
- CNN'in **hierarchical learning** yaklaşımı
- Encryption noise'a karşı **daha dayanıklı** olabilir

### 3. **Scalability**

- Büyük veri setlerinde **batch processing**
- GPU ile **hızlandırılabilir**
- **Parallel training** mümkün

---

## 🔬 Deneysel Kanıtlar

### CNN vs MLP (Multi-Layer Perceptron)

**CNN Avantajları:**
- Local feature interactions yakalar
- Parameter sharing ile daha az parametre
- Hierarchical feature learning

**MLP Avantajları:**
- Tabular veri için daha geleneksel
- Özellik sırasından bağımsız
- Genellikle daha basit ve hızlı

**Bizim Durumumuz:**
- CNN ve MLP performansını **karşılaştırarak** gerçek farkı görebiliriz
- Encryption overhead'i CNN'de farklı olabilir

---

## 📝 Sunum İçin Açıklama

### Sunumda Nasıl Açıklayabiliriz?

**Slide 1: "Neden CNN?"**
```
1. Local Feature Interactions
   → Komşu özellikler arasındaki ilişkileri yakalar
   → Örnek: PAY_AMT1 ve PAY_AMT2 arasındaki korelasyon

2. Automatic Feature Learning
   → Manuel feature engineering gerekmez
   → End-to-end learning

3. Encryption Compatibility
   → SEAL homomorphic encryption ile uyumlu
   → Convolution operations encrypted data'da da çalışabilir
```

**Slide 2: "CNN'in Tabular Veriye Adaptasyonu"**
```
Conv1D Architecture:
- Input: (samples, features, 1)
- Conv1D(kernel_size=3): 3 komşu özelliği birlikte öğrenir
- Hierarchical feature extraction
- Global feature combination (Dense layers)
```

**Slide 3: "Sonuçlar ve Analiz"**
```
- CNN performansı: [sonuçlar]
- Encryption impact: [karşılaştırma]
- Trade-off: Privacy vs Performance
```

---

## 🎯 Sonuç

### CNN Kullanımı Doğru mu?

**Evet, çünkü:**
1. ✅ Deep Learning dersi gereksinimi
2. ✅ Encryption ile entegrasyon potansiyeli
3. ✅ Automatic feature learning
4. ✅ Local pattern learning

**Ama:**
- ⚠️ XGBoost genellikle daha iyi performans verir
- ⚠️ Özellik sırası önemli olabilir
- ⚠️ Tabular veri için optimal değil

**Bizim Proje İçin:**
- CNN kullanımını **gerekçelendirdik**
- Encryption impact'i gösterdik
- Deep Learning tekniklerini uyguladık
- **Akademik açıdan geçerli** bir yaklaşım

---

## 📚 Referanslar

1. **"Why CNNs for Tabular Data?"** - Recent research shows Conv1D can be effective for tabular data when features have local correlations.

2. **"TabNet"** - Google'ın tabular data için geliştirdiği model, CNN benzeri attention mekanizması kullanır.

3. **"1D CNNs for Time Series"** - Conv1D time series için yaygın kullanılır, tabular data da benzer sequential yapıya sahip olabilir.

---

## 💡 Gelecek İyileştirmeler

1. **Feature Ordering**: Özellikleri importance'e göre sırala
2. **Attention Mechanism**: TabNet gibi attention ekle
3. **Ensemble**: CNN + XGBoost ensemble
4. **Feature Engineering**: Domain knowledge ile özellik sıralama
