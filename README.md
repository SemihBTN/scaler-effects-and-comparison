# Feature Scaling Effects & Comparison / Özellik Ölçeklendirme Etkileri ve Karşılaştırması

Bu çalışma; farklı veri dağılımları (Normal Dağılım, Sağa Çarpık Dağılım ve Aykırı Değer İçeren Dağılım) üzerinde en sık kullanılan üç ölçeklendirme yönteminin (`StandardScaler`, `MinMaxScaler`, `RobustScaler`) etkilerini görsel olarak karşılaştırmaktadır.

---

# 🇹🇷 TÜRKÇE ANALİZ

## 📊 Ölçeklendirici Etkileri Grafik Analizi

![Scaler Effects](scaler_effects.png)

Grafikteki 3 farklı veri yapısı ve ölçeklendiricilerin bu yapılara verdiği tepkiler şu şekildedir:

### 1. Normal Dağılım (`normal_feature`)
*   **Orijinal:** Veri 35 ile 60 arasında doğal bir çan eğrisi çizer.
*   **StandardScaler:** Veriyi tam olarak ortalaması `0`, standart sapması `1` olacak şekilde `-3` ile `2` arasına çeker. Normal dağılımlar için en ideal yöntemdir.
*   **MinMaxScaler:** Dağılımın şeklini hiç bozmadan veriyi tamamen `0` ile `1` arasına sıkıştırır.
*   **RobustScaler:** Medyanı `0` noktasına alarak veriyi çeyreklikler arası açıklığa (IQR) göre ölçekler. Sonuç `StandardScaler` ile benzer bir aralıktadır.

### 2. Sağa Çarpık Dağılım (`positive_skewed`)
*   Üç ölçeklendirici de dağılımın genel çarpıklık (skewness) yapısını bozmaz, ancak veriyi kendi matematiksel kurallarına göre farklı alt ve üst sınırlara taşır. `MinMaxScaler` yine jilet gibi `0` ve `1` aralığına oturtur.

### 3. Aykırı Değer İçeren Dağılım (`with_outliers`) - En Kritik Nokta! 🎯
*   **Orijinal:** Verilerin büyük kısmı 25-50 arasında yığılmışken, 200 değerine kadar uzanan çok güçlü aykırı değerler (outliers) vardır.
*   **StandardScaler & MinMaxScaler Tehlikesi:** İki yöntem de bu aykırı değerlerden doğrudan etkilenir. `MinMaxScaler` tüm ana veriyi `0` ile `0.2` arasına hapseder çünkü 200 değeri `1` sınırını işgal etmiştir. Verinin büyük kısmı sıkışarak bilgi kaybına uğrar.
*   **RobustScaler Mucizesi:** Aykırı değerlere karşı tamamen bağışıktır. Ölçeklendirmeyi ortalama yerine **medyan** ve **IQR** üzerinden yaptığı için ana dağılımı korur (`-2` ile `5` arası), aykırı değerleri ise grafiğin sağ tarafında (`10` ile `35` arasında) izole eder.

---

## 🎯 Ölçeklendirici Seçim Kılavuzu

1.  **Veride Aykırı Değer Varsa:** Kesinlikle **`RobustScaler`** kullanılmalıdır. Aksi halde model aykırı değerlerin baskısı altında ezilir.
2.  **Veri Normal Dağılıyorsa ve Yapay Sinir Ağları kullanılacaksa:** Genellikle **`StandardScaler`** tercih edilir.
3.  **Görüntü İşleme (Pixel Değerleri) veya Sınırları Belli `[0, 1]` Aralıkları İçin:** **`MinMaxScaler`** en doğru tercihtir.

<br>
<hr>
<br>

# 🇺🇸 ENGLISH ANALYSIS

## 📊 Scaler Effects Graphical Analysis

![Scaler Effects](scaler_effects.png)

The visualization demonstrates how three fundamental scaling techniques (`StandardScaler`, `MinMaxScaler`, `RobustScaler`) respond to three distinct types of data distributions:

### 1. Normal Distribution (`normal_feature`)
*   **Original:** The raw data exhibits a classic bell curve shaped between 35 and 60.
*   **StandardScaler:** Shifts and rescales the data into a range of roughly `-3` to `2`, successfully achieving a mean of `0` and a standard deviation of `1`. This is the gold standard for normally distributed features.
*   **MinMaxScaler:** Compresses the entire distribution perfectly into a strict bounded interval of `[0, 1]`.
*   **RobustScaler:** Centers the data around a median of `0` and scales it based on the Interquartile Range (IQR).

### 2. Positively Skewed Distribution (`positive_skewed`)
*   All three scalers preserve the inherent positive skewness of the original data while mapping the values into their respective mathematical boundaries. `MinMaxScaler` forces the distribution into the rigid `[0, 1]` window.

### 3. Distribution with Outliers (`with_outliers`) - The Crucial Takeaway! 🎯
*   **Original:** Most data points are clustered tightly between 25 and 50, but extreme outliers stretch all the way up to 200.
*   **The Pitfall of StandardScaler & MinMaxScaler:** Both scalers are highly sensitive to extreme values. `MinMaxScaler` crushes the core variance of the data, squeezing the main cluster into a narrow `[0, 0.2]` window because the value 200 claims the maximum boundary of `1`.
*   **The Power of RobustScaler:** Immune to outliers. Because it calculates scale using the **median** and **IQR** rather than the mean, the main data cluster remains perfectly spread out and uncrushed, while the extreme outliers are correctly isolated further to the right.

---

## 🎯 Quick Scaler Selection Guide

1.  **When Outliers are Present:** Always prefer **`RobustScaler`** to protect the main data distribution from being compressed.
2.  **When Data is Normally Distributed (e.g., for Neural Networks):** **`StandardScaler`** is typically the best choice.
3.  **When Bounded Intervals are Required (e.g., Image Processing / Pixels):** **`MinMaxScaler`** is the ideal solution to map values strictly between `0` and `1`.
