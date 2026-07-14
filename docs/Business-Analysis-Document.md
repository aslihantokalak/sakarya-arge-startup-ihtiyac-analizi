# İş Analizi Dokümanı (Business Analysis Document)

## 1. Amaç

[`Sector-Gap-Analysis.md`](Sector-Gap-Analysis.md) içinde, MARKA'nın 2018 Sakarya paydaş toplantısı raporuna dayanarak tespit edilen boşluklardan **G4 (Bilgi/Ürün Görünürlüğü)**, **G5 (İstihdam Arz-Talep Eşleştirme)** ve **G7 (Yerli Yazılım Görünürlüğü)** — paydaşlarca doğrudan bir "portal/bilgi bankası" olarak talep edilmiştir (bkz. rapor Tedbir 3 ve Tedbir 4, s.27). Bu doküman, bu üç boşluğu MVP kapsamında çözecek bir **İhtiyaç Bildirimi ve Eşleştirme Platformu** (ArGe Köprü) için as-is/to-be süreç analizi, iş kuralları ve gereksinimleri tanımlar.

G1 (Mesleki Eğitim), G2 (Ar-Ge/Teknoloji Seviyesi), G3 (Akademi-Sanayi İşbirliği) ve G8 (Bölgesel Ar-Ge Kapasitesi) yapısal sorunlardır; MVP bunları tek başına çözemez ama görünürlük ve yönlendirme yoluyla etkilerini azaltabilir (bkz. Kapsam Dışı).

## 2. As-Is Süreç (Mevcut Durum)

```
Şirket/kurum ihtiyaç fark eder
        │
        ▼
Kişisel ağ / e-posta / telefon ile Kalkınma Ajansı'na veya üniversiteye ulaşır
        │
        ▼
Kayıt altına alınmaz, takibi kişiye bağlıdır
        │
        ▼
Yanıt süresi belirsiz, çoğu zaman geri dönüş olmaz
```

**Sorunlar:** Kayıt yok → önceliklendirme yok → tekrarlayan talepler görünmez → kurum kaynak planlaması yapamaz. (Bu akışın varlığı MARKA raporunda dolaylı olarak da doğrulanır: portal/eşleştirme önerisinin katılımcılarca ayrıca dile getirilmiş olması, mevcut bir merkezi mekanizmanın olmadığını gösterir.)

## 3. To-Be Süreç (Önerilen)

```
Şirket/kurum platforma ihtiyaç bildirimi girer
        │
        ▼
Sistem: kategori + aciliyet + bölge bilgisiyle kaydeder
        │
        ▼
Eşleştirme motoru uygun kaynağı/kurumu önerir
        │
        ▼
Kalkınma Ajansı / Teknokent temsilcisi bildirimi görür, yönlendirme yapar
        │
        ▼
Şirket durumu platform üzerinden takip eder
```

## 4. Fonksiyonel Gereksinimler

| ID | Gereksinim | Öncelik | İlgili Boşluk |
|----|------------|---------|----------------|
| FR-01 | Sistem, kurum/şirket tipini (Ar-Ge/Start-up/Scale-up/Yerli Yazılım Üreticisi) kayıt sırasında alabilmelidir | Must | G4, G5, G7 |
| FR-02 | Sistem, ihtiyaç bildirimi oluşturma formunda kategori seçimini zorunlu kılmalıdır: "Ürün/Bilgi Görünürlüğü", "İstihdam Eşleştirme", "Yerli Yazılım Görünürlüğü", "Mesleki Eğitim/Danışmanlık", "Akademi-Sanayi İşbirliği" | Must | G1-G7 |
| FR-03 | Sistem, aynı kurumun aynı kategoride 30 gün içinde birden fazla açık bildirim oluşturmasını engellemelidir | Must | — |
| FR-04 | Sistem, kurum temsilcisinin tüm açık bildirimleri kategori/aciliyet bazında filtreleyip listeleyebildiği bir panel sunmalıdır | Must | G4, G5 |
| FR-05 | Sistem, bir bildirim "eşleştirildi" durumuna geçtiğinde ilgili tarafa bildirim (e-posta) göndermelidir | Should | — |
| FR-06 | Sistem, "Ürün/Bilgi Görünürlüğü" kategorisindeki bildirimleri herkese açık bir bilgi bankası görünümünde listeleyebilmelidir (MARKA Tedbir 3'e karşılık gelir) | Should | G4 |
| FR-07 | Sistem, "İstihdam Eşleştirme" kategorisindeki bildirimleri üniversite/meslek okulu temsilcilerine otomatik iletmelidir (MARKA Tedbir 4'e karşılık gelir) | Should | G5 |

## 5. Fonksiyonel Olmayan Gereksinimler

- **Kullanılabilirlik:** Form doldurma süresi kısa tutulmalı; MARKA raporundaki katılımcı geri bildirimleri de karmaşık olmayan, hızlı erişilebilir çözümlere vurgu yapmaktadır (bkz. s.29, internet erişimi ve kullanım kolaylığı vurgusu).
- **Güvenilirlik:** Platform, tanımlı kurumlarla (teknokent, kalkınma ajansı, üniversite) ilişkilendirilmeli; genel bir ilan panosu izlenimi vermemeli.
- **Erişilebilirlik:** Mobil tarayıcıdan da kullanılabilir olmalı.

## 6. Kullanıcı Hikayeleri (User Stories)

- **US-01 (G4):** Bir üretici/KOBİ olarak, yüksek katma değerli ürünümü (cins, miktar, kullanım alanı, fiyat) ilan edebilmek istiyorum ki potansiyel alıcılar/yatırımcılar bana ulaşabilsin.
  - *Kabul Kriteri:* "Ürün/Bilgi Görünürlüğü" kategorisinde ürün adı, kullanım alanı ve fiyat aralığı alanları zorunludur.
- **US-02 (G5):** Bir sanayici olarak, nitelikli personel ihtiyacımı üniversite/meslek okuluna iletebilmek istiyorum ki eğitim müfredatı ihtiyacıma göre yönlendirilsin.
  - *Kabul Kriteri:* "İstihdam Eşleştirme" kategorisinde pozisyon ve gerekli yetkinlik alanı seçilmeden form gönderilemez.
- **US-03 (G7):** Bir yerli yazılım üreticisi olarak, ürünümü ilgilenebilecek bölge firmalarına görünür kılmak istiyorum.
  - *Kabul Kriteri:* "Yerli Yazılım Görünürlüğü" kategorisinde ürün kategorisi (ör. ERP, IoT, siber güvenlik) seçimi zorunludur.
- **US-04:** Kurum temsilcisi olarak, açık bildirimleri kategoriye göre filtreleyip listeleyebilmek istiyorum.
  - *Kabul Kriteri:* Panelde kategori filtresi ve varsayılan "aciliyet: yüksek → düşük" sıralaması bulunur.

## 7. İş Kuralları (Business Rules)

1. Zorunlu alanlar: kurum/şirket tipi, kategori, aciliyet
2. 30 gün içinde aynı kategori için tekilleştirme kuralı
3. "Ürün/Bilgi Görünürlüğü" kategorisindeki bildirimler herkese açık listelenir (diğer kategoriler yalnızca kurum temsilcisine görünür)
4. "İstihdam Eşleştirme" kategorisindeki bildirimler otomatik olarak üniversite/meslek okulu temsilcisine yönlendirilir

## 8. Kapsam Dışı (Out of Scope)

- Mesleki eğitim müfredatının değiştirilmesi (G1) — bu bir kamu politikası konusudur, platform yalnızca ihtiyacı görünür kılar
- Akademisyen döner sermaye/idari mevzuat sorunlarının çözümü (G3) — kapsam dışı, kurumsal düzeyde bir sorundur
- Ödeme/finansman transferi işlemleri
- Uluslararası mentor/yatırımcı ağı entegrasyonu
