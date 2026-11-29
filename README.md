# Diary Sentiment Analysis (Günlük Duygu Analizi)

Günlük metinleri üzerinde doğal dil işleme (NLP) yöntemleri kullanarak duygu durumu analizi (pozitif, negatif, nötr) gerçekleştiren Python tabanlı analiz uygulaması.

## Proje Hakkında

Bu proje, kullanıcıların yazdığı günlük kayıtlarının duygusal eğilimlerini otomatik olarak tespit etmek ve zaman içindeki duygu değişimlerini gözlemlemek amacıyla geliştirildi. Metin ön işleme adımlarının ardından duygu skorlaması yapılarak sonuçlar kullanıcıya sunulur.

## Özellikler

* **Metin Ön İşleme:** Noktalama işaretlerinin temizlenmesi, küçük harfe çevirme ve gereksiz kelimelerin (stop-words) ayıklanması.
* **Duygu Sınıflandırma:** Girilen günlük metinlerinin pozitif, negatif veya nötr olarak etiketlenmesi ve duygu skorlarının hesaplanması.
* **Veri Görselleştirme / Arayüz:** Analiz sonuçlarının grafiklerle veya etkileşimli arayüz üzerinden takip edilmesi.

## Kullanılan Teknolojiler

* Python
* Doğal Dil İşleme Kütüphaneleri (NLTK / TextBlob / Scikit-learn)
* Pandas
* Streamlit / Matplotlib *(kullandığın araca göre düzenleyebilirsin)*

## Kurulum ve Çalıştırma

Projeyi yerel ortamda çalıştırmak için:

1. Depoyu klonlayın:
   ```bash
   git clone [https://github.com/nisanurs7/diary-sentiment-analysis.git](https://github.com/nisanurs7/diary-sentiment-analysis.git)
   cd diary-sentiment-analysis
