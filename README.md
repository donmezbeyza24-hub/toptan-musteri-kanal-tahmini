# Toptan Satış Müşteri Kanalı Tahmini (Wholesale Customer Channel Prediction)

Bu proje, **Wholesale Customers** veri setini kullanarak toptan satış müşterilerinin yıllık harcama kalemlerine göre hangi işletme kanalına (**Otel/Restoran/Kafe** veya **Perakendeci**) ait olduğunu **Karar Ağacı (Decision Tree)** algoritması ile tahmin eden bir makine öğrenmesi çalışmasıdır.

## Veri Seti Hakkında
* **Örnek Sayısı:** 440 işletme
* **Özellikler (Bağımsız Değişkenler):** İşletmelerin 6 farklı ürün grubundaki yıllık harcama miktarları:
  * `Fresh` (Taze ürünler)
  * `Milk` (Süt ürünleri)
  * `Grocery` (Gıda / Market ürünleri)
  * `Frozen` (Dondurulmuş ürünler)
  * `Detergents_Paper` (Deterjan ve kağıt ürünleri)
  * `Delicassen` (Şarküteri ürünleri)
* **Hedef Değişken (`Channel`):**
  * `1`: Otel / Restoran / Kafe (298 işletme)
  * `2`: Perakendeci (142 işletme)
* Veri setinde eksik değer bulunmamaktadır.

## Proje Adımları ve Metodoloji
1. **Veri İnceleme ve Hazırlık:** Veri boyutları ve eksik değer kontrolleri yapılmış, 6 harcama kategorisi girdi (`X`), müşteri kanalı ise hedef değişken (`y`) olarak belirlenmiştir.
2. **Veri Bölme:** Sınıf dağılımı korunarak (`stratify=y`) veri seti %80 eğitim (352 işletme) ve %20 test (88 işletme) olarak ayrılmıştır.
3. **Model Eğitimi:** Aşırı öğrenmeyi (overfitting) önlemek amacıyla maksimum derinliği 3 (`max_depth=3`) olarak ayarlanan bir `DecisionTreeClassifier` modeli eğitilmiştir.
4. **Değerlendirme ve Özellik Önemi Analizi:** Test seti üzerinde doğruluk skoru ve karmaşıklık matrisi (confusion matrix) hesaplanmış; hangi ürün grubunun müşteri türünü ayırt etmede en belirleyici olduğu görselleştirilmiştir.
5. **Canlı Tahmin Fonksiyonu:** Yeni bir işletmenin harcama değerleri girildiğinde doğrudan müşteri grubunu döndüren `isletme_tahmin_et()` fonksiyonu geliştirilmiştir.

## Elde Edilen Sonuçlar

* **Test Doğruluğu (Accuracy):** %94.32 (88 test işletmesinden 83 doğru, 5 yanlış tahmin)

### Karmaşıklık Matrisi (Test Seti)
| | Tahmin: Otel / Restoran / Kafe | Tahmin: Perakendeci |
| :--- | :---: | :---: |
| **Gerçek: Otel / Restoran / Kafe** | 57 | 3 |
| **Gerçek: Perakendeci** | 2 | 26 |

* **Öne Çıkan Bulgu:** Değişken önem analizi sonucunda, işletmenin perakendeci mi yoksa otel/restoran/kafe mi olduğunu belirlemede en kritik değişkenlerin **Deterjan/Kağıt (`Detergents_Paper`)** ve **Gıda (`Grocery`)** harcamaları olduğu görülmüştür.

## Kurulum ve Çalıştırma

1. Depoyu bilgisayarınıza klonlayın:
   ```bash
   git clone [https://github.com/donmezbeyza24-hub/toptan-musteri-kanal-tahmini.git](https://github.com/donmezbeyza24-hub/toptan-musteri-kanal-tahmini.git)
   cd toptan-musteri-kanal-tahmini
