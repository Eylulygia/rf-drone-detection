# 01 · Gereksinimler (Requirements)

**Sürüm:** 0.1 (taslak) · **Durum:** Ekip incelemesinde

Her gereksinimin bir kimliği, önceliği (M = zorunlu, S = olmalı, C = olabilir) ve doğrulama yöntemi (T = test, A = analiz, I = inceleme, D = gösterim) vardır. Bir gereksinim değişirse sürüm tablosuna not düşülür.

## 1. Kapsam

- **Hedef:** Tüketici sınıfı İHA'ların 2,4 GHz ve 5,8 GHz bantlarındaki kumanda ve video sinyalleri
- **Yöntem:** Yalnızca pasif dinleme. Karıştırma, engelleme veya yayın yapılmaz.
- **Donanım:** Tek alıcı istasyonu, 4 kanal
- **Mesafe:** En fazla 100 m. En az iki farklı İHA modeliyle ölçüm yapılır.
- **Kapsam dışı:** Çok istasyonlu konumlandırma, aktif karıştırma ve kumanda bağlantısı olmadan uçan İHA'lar

## 2. İşlevsel gereksinimler

| ID | Gereksinim | Öncelik | Doğrulama |
|---|---|---|---|
| DET-01 | Sistem, ortam gürültü tabanını sürekli kestirip enerji tabanlı tespit yapacak. | M | T |
| DET-02 | Tespit gecikmesi (sinyalin başlangıcından olay üretimine kadar) 1 saniyenin altında olacak. | M | T |
| DET-03 | Yanlış alarm oranı %5'in altında olacak. | M | T |
| CLS-01 | Sınıflandırıcı en az şu sınıfları ayıracak: İHA, Wi-Fi, Bluetooth, arka plan. | M | T |
| CLS-02 | Kontrollü koşullarda sınıflandırma doğruluğu en az %90 olacak (k-katlı çapraz doğrulama, ayrı test kümesi). | M | T, A |
| CLS-03 | Model gömülü işlemcide gerçek zamanlı çalışabilecek boyutta olacak. | M | A |
| DOA-01 | Geliş açısı, kalibre edilmiş kanallar arası faz farkından kestirilecek. | M | T |
| DOA-02 | 90 derecelik sektörde ve 100 m'ye kadar mesafede yön hatası RMS 20 derecenin altında olacak. | M | T |
| CAL-01 | Kanal başına kazanç ve gürültü ölçülecek. Kanallar arası faz ofsetleri kalibre edilecek, kalıntı faz hatası 5 derecenin altında olacak. | M | T |
| CAL-02 | Kalibrasyon öncesi ve sonrası hata ayrı raporlanacak. | M | I |
| REF-01 | Aynı ölçütler tek kanallı referans yapılandırmada da ölçülecek. | M | T |

## 3. Yazılım gereksinimleri

| ID | Gereksinim | Öncelik | Doğrulama |
|---|---|---|---|
| SW-01 | Algoritma hattı, donanım olmadan açık veri kümesi ve sentetik sinyallerle çalıştırılıp test edilebilecek. | M | T |
| SW-02 | Her modülün donanımsız birim testleri olacak ve CI'da otomatik koşacak. | M | T |
| SW-03 | Her ölçüm koşusu; yazılım sürümünü (git hash), yapılandırmayı ve ham veriyi bir manifest ile birlikte kaydedecek. | M | I |
| SW-04 | Sonuç tabloları ve grafikler ham kayıtlardan betikle üretilecek, elle düzenlenmeyecek. | M | I |
| SW-05 | Ham veri kümeleri repoya eklenmeyecek. Nereden ve nasıl indirileceği `data/README.md` dosyasında belgelenecek. | M | I |

## 4. Açık sorular

| # | Soru | Durum |
|---|---|---|
| Q-01 | Nihai bant ve mimari (doğrudan örnekleme mi, ara frekans mı) | Literatür taramasından sonra |
| Q-02 | Gömülü işlemci (MCU, Linux tabanlı kart veya FPGA'li SoC) | Açık |
| Q-03 | Örnekleme hızı ve kanal başına bant genişliği | Açık |
| Q-04 | Kullanılacak açık veri kümesi ve sınıf eşlemesi | Açık |

## Sürüm geçmişi

| Sürüm | Tarih | Değişiklik |
|---|---|---|
| 0.1 | 2026-12-05 | Proje önerisinden ilk taslak |
