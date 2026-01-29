# Coğrafi Sınır & WKT Dönüştürücü

Bu proje, resim formatındaki haritaları (ülke sınırları, bölge haritaları vb.) görüntü işleme teknikleriyle analiz ederek **WKT (Well-Known Text)** formatında coğrafi veriye dönüştüren web tabanlı bir araçtır.

[🔴 CANLI DEMO İÇİN TIKLAYINIZ](https://erdemalpar.github.io/ResimdenCizgiTaslagiOlusturucu/)

## 🌟 Özellikler

*   **Görüntü İşleme:** Yüklenen harita görsellerindeki sınırları otomatik algılar (Edge Detection).
*   **Koordinat Sistemi (CRS) Desteği:**
    *   **ITRF96 / EPSG:4326:** Enlem/Boylam formatı.
    *   **TUREF / EPSG:5255:** Metrik projeksiyon sistemi.
    *   **Piksel:** Ham görüntü koordinatları.
*   **Georeferencing (Coğrafi Konumlandırma):** Haritanın köşe koordinatlarını girerek pikselleri gerçek dünya koordinatlarına dönüştürür.
*   **WKT Çıktısı:** Sonuçları `MULTIPOLYGON` (Alan) veya `MULTIPOINT` (Nokta Bulutu) olarak üretir.
*   **Gelişmiş Ayarlar:**
    *   **Eşik (Threshold):** Kenar algılama hassasiyeti.
    *   **Sadeleştirme:** Köşe noktası azaltma optimizasyonu.
    *   **Gürültü Filtresi:** Küçük ve gereksiz detayları temizleme.

## 🚀 Kullanım

1. **Görsel Yükle:** Harita görselinizi sürükleyip bırakın veya seçin.
2. **Ayarları Yap:** Kenar algılama hassasiyetini ve diğer parametreleri sağ panelden ayarlayın.
3. **Koordinatları Gir:** Sol panelden CRS seçin ve haritanın köşe koordinatlarını (Sol-Üst, Sağ-Alt) girin.
4. **WKT Üret:** "WKT ÜRET" butonuna basarak veriyi oluşturun ve kopyalayın.

## 🛠 Kurulum

Bu proje tamamen **istemci tarafında (client-side)** çalışır. Herhangi bir sunucu kurulumu gerektirmez.

1. Depoyu klonlayın:
   ```bash
   git clone https://github.com/erdemalpar/ResimdenCizgiTaslagiOlusturucu.git
   ```
2. `index.html` dosyasını tarayıcınızda açın.

## 🤝 Katkıda Bulunma

Hata bildirimleri ve özellik istekleri için lütfen "Issues" bölümünü kullanın. Pull request'ler memnuniyetle kabul edilir.
