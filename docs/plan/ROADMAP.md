# Yol Haritası: Yazılım Tarafı

**Sahibi:** Eylül Medine Kamar (yazılımın tamamı: sinyal işleme, makine öğrenmesi, gömülü hat, ölçüm araçları)
**Süre:** 8 ay. Varsayılan başlangıç Aralık 2026, bitiş Temmuz 2027. Tarihleri takvime göre güncelle.

Her fazın sonunda üç şey olmalı:
- **Teslim:** Repoda çalışan bir şey
- **Kanıt:** `evidence/` altında rakamlar
- **CV maddesi:** Tek cümlelik, rakamlı bir madde

---

## Genel bakış

| Faz | Ay | Odak | Bağımlılık | Çıkış ölçütü |
|---|---|---|---|---|
| 0 | Ara (1–2. hafta) | Temeller ve kurulum | Yok | Ortam hazır, 3 makale özeti, veri kümesi seçildi |
| 1 | Ara–Oca | Açık veri kümesinde hat | Yok | Tespit, öznitelik ve sınıflandırıcı; k-katlı doğruluk ve gecikme raporu |
| 2 | Şub–Mar | Gömülü, gerçek zamanlı hat | İşlemci kararı (Q-02) | Hedef kartta bloklar halinde akan, ölçülmüş gecikmeli hat |
| 3 | Mar–Nis | Kalibrasyon ve yön kestirimi | Çok kanallı veri (simülasyon veya kart) | Simülasyonda ve laboratuvarda RMS yön hatası, kalibrasyon öncesi/sonrası |
| 4 | May–Haz | Saha ölçümleri | Çalışan alıcı ve İHA | Koşturucu, manifest ve tüm koşullarda 10'ar tekrar |
| 5 | Tem | Değerlendirme ve yayın | Ölçümler | İstatistik, rapor, açık veri kümesi, demo videosu, public repo |

**Ana fikir:** Donanım hazır olmadan yazılımın %70'i bitmiş olmalı. Önerideki takvime göre ön yüz 7. ayın sonunda tamamlanıyor. Bu yüzden faz 1–3, veri kümesi, simülasyon ve tek kanallı erken veriyle ilerler.

---

## Faz 0: Temeller (1–2. hafta)

**Öğren**
- Örnekleme ve Nyquist; IQ (karmaşık taban bant) neden kullanılır
- FFT, pencereleme, Welch PSD; dB, dBm ve SNR
- Kanal ve bant: 2,4 GHz ve 5,8 GHz'te Wi-Fi, Bluetooth (frekans atlamalı) ve İHA kumanda/video sinyallerinin spektrumda nasıl göründüğü

**Yap**
- [ ] Python ortamı: numpy, scipy, matplotlib, scikit-learn, jupyter
- [ ] Önerideki 3 temel makaleyi oku ve her biri için yarım sayfalık özet yaz (`docs/literature.md`):
  - Al-Sa'd vd. 2019: veri kümesi nasıl kaydedildi, sınıflar ve formatlar ne
  - Sazdić-Jotić vd. 2024: alanın genel durumu ve zorluklar
  - Almubairik ve El-Alfy 2024: genlik spektrumu mu, faz spektrumu mu
- [ ] Veri kümesini seç ve `data/README.md` dosyasına yaz: kaynak, lisans, boyut, örnekleme hızı, sınıflar, dosya formatı
- [ ] `docs/decisions/0001-dataset.md`: neden bu veri kümesi

**Çıkış:** Bir örnek kaydı yükleyip spektrumunu çizebiliyorsun ve ne gördüğünü açıklayabiliyorsun.

---

## Faz 1: Açık veri kümesinde hat (3–8. hafta)

| Hafta | İş | Kendini kontrol |
|---|---|---|
| 3 | **Veri yükleyici:** Kayıtları sınıf etiketiyle oku, segmentlere böl. Train/test ayrımını *kayıt bazında* yap, segment bazında değil (sızıntıyı önler). | Her sınıftan kaç segment var? Tablo halinde yaz. |
| 4 | **Enerji tabanlı tespit:** Pencere gücü, gürültü tabanı kestirimi (alt yüzdelik), eşik, histerezis, en kısa olay süresi. Sentetik gürültü ve patlama ile birim testleri. | Saf gürültüde sıfır olay. Bilinen bir patlamada doğru başlangıç ve bitiş. |
| 5 | **Öznitelikler:** Welch PSD'den toplam güç, tepe/ortalama, spektral merkez, yayılım, düzlük, %90 dolu bant, alt bant enerjileri. | Ton için düzlük ≈ 0, gürültü için ≈ 1 çıkıyor mu? |
| 6 | **Temel sınıflandırıcı:** scikit-learn ile Random Forest ve SVM; 5-katlı çapraz doğrulama; karışıklık matrisi ve F1. | Doğruluk ne? Hangi sınıflar birbirine karışıyor, neden? |
| 7 | **Gecikme ve model boyutu:** Segment başına tespit, öznitelik ve sınıflandırma süresi; modelin bellek boyutu. Gömülüye sığacak mı? | p50/p99 gecikme tablosu. 1 saniye bütçesinin ne kadarı harcanıyor? |
| 8 | **Rapor v0:** `evidence/dataset-v0/` altına sonuçlar, grafikler ve manifest. README'deki tabloyu güncelle. | Biri repoyu klonlayınca tek komutla aynı rakamları üretebiliyor mu? |

**Dikkat edilecekler**
- Çapraz doğrulamada aynı kaydın segmentleri hem train'de hem test'te olursa doğruluk yapay olarak yüksek çıkar. Bu en sık yapılan hata.
- Önce basit model. Derin öğrenmeyi ancak basit model %90'ı geçemezse dene. Gömülüye taşımak da çok daha kolay olur.

**CV maddesi (örnek):** "Açık İHA RF veri kümesinde enerji tabanlı tespit ve spektral öznitelikli sınıflandırma hattı geliştirdim. 5-katlı çapraz doğrulamada %X doğruluk, segment başına p99 Y ms gecikme."

---

## Faz 2: Gömülü ve gerçek zamanlı hat (Şubat–Mart)

**Önce ekiple karar ver (ADR yaz):**
- Q-02: İşlemci ne olacak? Mikrodenetleyici (STM32H7 gibi), Linux tabanlı kart (Raspberry Pi, Jetson) ya da FPGA'li SoC (Zynq gibi)?
- Q-03: Örnekleme hızı ve kanal başına bant genişliği. Veri hızını hesapla: kanal sayısı × örnekleme hızı × örnek başına bayt. Bu, hangi işlemcinin yetişeceğini belirler.

**Yap**
- [ ] Python hattını C/C++'a taşı: önce masaüstünde, Python çıktısıyla bire bir karşılaştırarak test et (aynı girdiyle aynı öznitelikler çıkmalı)
- [ ] Bloklar halinde akış: halka tampon (ring buffer), üretici/tüketici, DMA veya sürücüden gelen blokların kaybolmadan işlenmesi
- [ ] Mikrodenetleyici seçilirse FreeRTOS ile görevler: edinme, tespit, öznitelik, sınıflandırma, çıktı. Linux seçilirse thread'ler ve kilitsiz kuyruk.
- [ ] Modeli taşı: karar ağacı veya küçük bir ağ C koduna ya da hafif bir çıkarım kütüphanesine
- [ ] Gecikme bütçesi: her aşamanın süresini ölç ve tablo halinde yaz. Taşma ve kayıp sayaçları ekle.

**Erken veri önerisi:** Ticari bir SDR ile (2,4/5,8 GHz'i kapsayan bir model, örneğin ADALM-Pluto veya HackRF; ekip ve danışmanla seç) tek kanallı gerçek kayıt al. Böylece hattı kendi ortamınızın verisiyle donanım bitmeden denersin. Bu aynı zamanda önerideki "tek kanallı referans yapılandırma" için de veri olur.

**CV maddesi (örnek):** "Tespit ve sınıflandırma hattını [kart] üzerinde [FreeRTOS/Linux] ile gerçek zamanlı çalıştırdım. Blok başına p99 Z ms, sıfır örnek kaybı."

---

## Faz 3: Kalibrasyon ve yön kestirimi (Mart–Nisan)

**Öğren**
- Faz farkından geliş açısı: Δφ = 2π·d·sin(θ)/λ. Anten aralığı d ve λ/2 kuralı. Belirsizlik (aliasing) neden çıkar?
- Çok kanallı yöntemler: faz karşılaştırmalı (interferometrik) ve isteğe bağlı olarak MUSIC

**Yap**
- [ ] **Önce simülasyon:** Bilinen açıdan gelen sinyali 4 kanala, rastgele faz ofsetleri ve gürültüyle üret. Kalibrasyonsuz ve kalibrasyonlu yön hatasını karşılaştır.
- [ ] **Kalibrasyon prosedürü** (donanım ekibiyle): Bilinen bir referans sinyali (ortak kaynak veya bilinen açıdaki verici) ile kanal başına faz ve kazanç ofsetlerini ölç, tabloya yaz, uygula. Hedef: kalıntı faz hatası 5 derecenin altında.
- [ ] Laboratuvarda doğrula. Hata, kalibrasyon öncesi ve sonrası ayrı raporlanır (CAL-02).

**CV maddesi (örnek):** "4 kanallı faz farkı tabanlı yön kestirimi ve kanal kalibrasyonu geliştirdim. Kalıntı faz hatası X°, RMS yön hatası Y°."

---

## Faz 4: Saha ölçümleri (Mayıs–Haziran)

- [ ] **Ölçüm koşturucu:** Koşu başına manifest. İçinde yazılım sürümü (git hash), yapılandırma, tarih/saat, mesafe, açı, İHA modeli ve modu, ortam notu bulunur.
- [ ] **Saha protokolü** (`docs/field-protocol.md`): Hangi koşul, kaç tekrar, hangi sırayla. Güvenlik ve SHGM kuralları. Her koşul için kontrol listesi.
- [ ] Önce laboratuvarda prova, sonra açık alan. Her koşul en az 10 tekrar.
- [ ] Ham veriler `evidence/field-*` altına (büyükse harici depolamaya). Tablolar betikle üretilir.

---

## Faz 5: Değerlendirme ve yayın (Temmuz)

- [ ] İstatistik: ortalama, standart sapma, %95 güven aralığı; ROC ve karışıklık matrisleri; 4 kanal ile 1 kanal arasında eşleştirilmiş Wilcoxon testi
- [ ] Hipotezlerin sonucu: H1 (yanlış alarm en az %30 düşüyor mu?) ve H2 (RMS yön hatası 20 derecenin altında mı?)
- [ ] Rapor, açık veri kümesi (lisansıyla birlikte), 1–2 dakikalık demo videosu
- [ ] Repoyu public yap, README'deki sonuç tablosunu doldur, profilde sabitle, CV'ye son rakamlarla ekle

---

## Riskler

| Risk | Etki | Önlem |
|---|---|---|
| Donanım geç kalır (plan 7. ay) | Saha ölçümleri sıkışır | Faz 1–3'ü veri kümesi, simülasyon ve SDR ile bitir. Donanım ekibiyle ara kilometre taşı koy: 3–4. ayda tek kanallı kart. |
| Veri kümesi ile gerçek ortam farklı | Doğruluk sahada düşer | Kendi kayıtlarınla ince ayar yap; iki veri kaynağını ayrı ayrı raporla. |
| İşlemci veri hızına yetişmez | Gerçek zamanlı hedef kaçar | Faz 2'nin başında veri hızı hesabı yap; gerekirse ön işlemeyi (filtre, desimasyon) donanıma kaydır. |
| Çok yollu yayılım yön hatasını büyütür | H2 tutmaz | Açık alanda ölç, hatayı mesafe ve açıya göre ayrı raporla. |
| Sızıntılı çapraz doğrulama | Yanıltıcı yüksek doğruluk | Ayrımı kayıt bazında yap ve bunu belgele. |

## Çalışma düzeni

- **Haftalık:** Pazartesi plan, Cuma kısa not (`docs/log.md`: ne yaptım, ne öğrendim, ne takıldı). Danışman toplantısından önce son durumu güncelle.
- **Her iş için:** Küçük commit'ler, net mesajlar, her yeni modül için önce test.
- **Kararlar:** Önemli her seçim `docs/decisions/` altında 5–10 satırlık bir ADR olarak kaydedilir.
