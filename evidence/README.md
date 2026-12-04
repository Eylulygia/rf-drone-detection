# Kanıt (Evidence)

Her ölçüm veya değerlendirme koşusu kendi klasöründe tutulur:

```
evidence/<tür>-<YYYYMMDD-HHMM>/
├── manifest.json   yazılım sürümü (git hash), yapılandırma, veri kaynağı, koşul
├── results.csv     ham sonuçlar
├── summary.md      betikle üretilen özet tablo
└── figures/        betikle üretilen grafikler
```

Türler: `dataset-*` (açık veri kümesi), `lab-*` (laboratuvar), `field-*` (saha).

**Kurallar**
- Tablolar ve grafikler ham sonuçlardan betikle üretilir, elle düzenlenmez.
- Başarısız koşular da silinmez. Neden başarısız olduğu `summary.md` dosyasına yazılır.
