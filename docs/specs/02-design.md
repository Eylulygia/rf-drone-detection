# 02 · Tasarım (Design)

**Sürüm:** 0.1 (iskelet)

## 1. Yazılım mimarisi

```
acquisition ─► calibration ─► detection ─► features ─► classifier ─► doa ─► event output
```

| Modül | Girdi | Çıktı | Durum |
|---|---|---|---|
| `acquisition` | Donanım veya veri kümesi dosyası | Kanal başına karmaşık IQ blokları | ⚪ |
| `calibration` | IQ blokları ve kalibrasyon tablosu | Faz ve kazanç düzeltilmiş IQ | ⚪ |
| `detection` | IQ bloğu | Tespit maskesi, gürültü tabanı, olay listesi | ⚪ |
| `features` | Tespit edilen segment | Öznitelik vektörü | ⚪ |
| `classifier` | Öznitelik vektörü | Sınıf ve güven skoru | ⚪ |
| `doa` | Çok kanallı segment | Geliş açısı kestirimi | ⚪ |

## 2. Enerji tabanlı tespit (planlanan)

1. Sinyal sabit uzunlukta pencerelere bölünür ve her pencerenin ortalama gücü hesaplanır.
2. Gürültü tabanı, pencere güçlerinin alt yüzdeliğinden kestirilir. Kısa süreli patlamalar (burst) kestirimi yukarı çekmez.
3. Eşik, gürültü tabanının *k* dB üstüdür. Eşiği aşan ardışık pencereler bir olay olarak birleştirilir.
4. Histerezis ve en kısa olay süresi, tek pencerelik yanlış alarmları bastırır.

## 3. Öznitelikler (planlanan)

Welch güç spektral yoğunluğu üzerinden hesaplanan öznitelikler:

- **Toplam güç ve tepe/ortalama oranı:** Sinyalin ne kadar güçlü ve ne kadar dar bantlı olduğu
- **Spektral merkez ve yayılım:** Enerjinin hangi frekans etrafında, ne kadar geniş toplandığı
- **Spektral düzlük:** Gürültü benzeri (düz) mi, ton benzeri (sivri) mi
- **Doldurulmuş bant genişliği:** Enerjinin %90'ını içeren bant
- **Alt bant enerjileri:** Spektrumun eşit parçalarındaki enerji dağılımı

## 4. Açık tasarım kararları

Mimari kararlar `docs/decisions/` altında tek tek kaydedilir (ADR formatı).
