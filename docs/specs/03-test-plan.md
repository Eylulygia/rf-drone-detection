# 03 · Test Planı (Test Plan)

**Sürüm:** 0.1 (iskelet)

## 1. Seviyeler

| Seviye | Ne | Nerede |
|---|---|---|
| Birim | Her modül, sentetik sinyallerle | `tests/`, CI |
| Veri kümesi | Tespit ve sınıflandırma hattı, açık veri kümesiyle | `notebooks/`, `evidence/` |
| Laboratuvar | Kanal doğrulama: kazanç, gürültü, faz ofseti | `evidence/lab-*` |
| Saha | İHA ile kontrollü açık alan ölçümleri | `evidence/field-*` |

## 2. Saha deney tasarımı

- **Bağımsız değişkenler:** Mesafe; kanal sayısı ve yapılandırma (1 kanal veya 4 kanal); SNR; ortamdaki Wi-Fi ve Bluetooth yoğunluğu; İHA modu (bağlı bekleme, havada asılı kalma, uçuş, video aktarımı)
- **Bağımlı değişkenler:** Tespit oranı, yanlış alarm oranı, tespit gecikmesi, doğruluk ve F1 skoru, yön hatası (RMSE)
- **Tekrar ve istatistik:** Her koşul en az 10 kez tekrarlanır. Sonuçlar ortalama, standart sapma ve %95 güven aralığı ile verilir. Sınıflandırma için karışıklık matrisi ve ROC eğrileri kullanılır. 4 kanal ile 1 kanal karşılaştırmasında eşleştirilmiş Wilcoxon işaretli sıra testi uygulanır.
- **Güvenlik:** Uçuşlar yürürlükteki SHGM mevzuatına ve güvenlik kurallarına uygun yapılır. Yalnızca pasif dinleme yapılır.

## 3. Test listesi

| ID | Gereksinim | Test | Durum |
|---|---|---|---|
| UT-DET-* | DET-01 | Sentetik patlama ve gürültüde tespit ile gürültü tabanı kestirimi | ⚪ |
| UT-FEA-* | — | Bilinen sinyallerde öznitelik değerleri (ton ve gürültü ayrımı) | ⚪ |
| DS-CLS-01 | CLS-02 | Açık veri kümesinde k-katlı doğruluk ve F1 | ⚪ |
| LAB-CAL-01 | CAL-01 | Kanallar arası faz ofseti, kalibrasyon öncesi ve sonrası | ⚪ |
| FLD-DET-01 | DET-02, DET-03 | Sahada tespit gecikmesi ve yanlış alarm oranı | ⚪ |
| FLD-DOA-01 | DOA-02 | Sahada yön hatası RMSE | ⚪ |
| FLD-REF-01 | REF-01 | 4 kanal ve 1 kanal karşılaştırması (Wilcoxon) | ⚪ |
