# Sektörel Boşluk Analizi (Sector Gap Analysis)

> Bu doküman **gerçek, kaynağı belgelenmiş verilere** dayanır. Tüm veri kaynakları, erişim tarihleri ve güvenilirlik/sınırlılık notları için bkz. [`data/SOURCES.md`](../data/SOURCES.md). Ham veri: [`data/raw/`](../data/raw/), işlenmiş veri: [`data/processed/`](../data/processed/), analiz: [`notebooks/sektorel_ihtiyac_analizi.ipynb`](../notebooks/sektorel_ihtiyac_analizi.ipynb).

## Kullanılan Kaynaklar

1. **TÜİK — Araştırma-Geliştirme Faaliyetleri Araştırması, 2023**: TR42 bölgesi (Kocaeli, Sakarya, Düzce, Bolu, Yalova) Türkiye'nin toplam Ar-Ge harcamasının **%10,6**'sını gerçekleştiriyor (Ankara %29,7, İstanbul %28,9'un ardından 3. sırada). *Not: Bölge 5 ili kapsar, Sakarya'ya özgü ayrıştırılmış rakam mevcut değildir.*
2. **MARKA — 11. Kalkınma Planı Sakarya Yerel Paydaş Toplantıları Sonuç Raporu (Mart 2018)**: Sakarya'da gerçek kurum temsilcileriyle (SAMİB, Karasu OSB, MÜSİAD Sakarya, Sakarya Üniversitesi Teknoloji Fakültesi, KOSGEB Sakarya Md., Optimum STU, Optimak vd.) yapılmış "Teknolojiye Dayalı Yenilikçi ve Rekabetçi Üretim" ve "Bilgi ve İletişim Teknolojileri" masalarının çıktıları. *Not: 2018 tarihli, güncel rakamsal veri değil, dönemin niteliksel öncelik tespitidir.*

## Tespit Edilen Gerçek Boşluklar

| # | Kategori | Kaynak | Bulgu | Sayfa |
|---|----------|--------|-------|-------|
| G1 | Mesleki Eğitim ve Nitelikli İşgücü | MARKA 2018 | Sanayici nitelikli personele erişimde sorun yaşıyor; mesleki/teknik eğitimden gelenler teoride kalıyor, alaydan yetişenler pratiğe daha hakim. Masa oylamasında **en yüksek oyu alan** iki öncelikten biri. | s.25 |
| G2 | Ar-Ge ve Teknoloji Seviyesi | MARKA 2018 | Üretimde teknoloji düzeyi AB'ye kıyasla düşük; Ar-Ge çoğunlukla "tersine mühendislik" şeklinde yürütülüyor. | s.26 |
| G3 | Akademi-Sanayi İşbirliği | MARKA 2018 | Akademisyenlerin işletmelerle birebir çalışması mali/idari zorluklarla (döner sermaye kesintileri, olumsuz söylentiler) engelleniyor. | s.26 |
| G4 | Bilgi/Ürün Görünürlüğü | MARKA 2018 | Yüksek katma değerli ürünler için bir **portal/bilgi bankası** kurulması doğrudan önerildi (Tedbir 3). | s.27 |
| G5 | İstihdam Arz-Talep Eşleştirme | MARKA 2018 | Nitelikli istihdama erişim için üniversite/meslek okulu/TSO'larca işletilecek bir **arz-talep eşleştirme portalı** önerildi (Tedbir 4). | s.27 |
| G6 | Dijitalleşme Yaygınlaştırma | MARKA 2018 | BİT'in eğitim, sağlık, kentsel yaşamda kullanımının yaygınlaştırılması masanın **en yüksek oylu** (7 oy) önceliği oldu. | s.29 |
| G7 | Yerli Yazılım Görünürlüğü | MARKA 2018 | Yerli yazılım üreten firmalara ulaşılabilecek bir platform önerisi (4 oy, 2. öncelik). | s.29 |
| G8 | Bölgesel Ar-Ge Kapasitesi | TÜİK 2023 | TR42 bölgesi Ar-Ge harcamasında Türkiye genelinin yalnızca %10,6'sını oluşturuyor; Ankara/İstanbul'un çok gerisinde. | — |

## Yorumlama ve Sınırlılıklar

- **G4, G5 ve G7** doğrudan bir "ihtiyaç eşleştirme/portal" çözümünü işaret ediyor — bu, `docs/Business-Analysis-Document.md` içindeki MVP önerisinin **gerçek paydaşlarca 2018'de zaten talep edilmiş** olduğunu gösteriyor. Yani önerilen çözüm kurgusal bir varsayım değil, kayıtlı bir talebe dayanıyor.
- **G1, G2, G3** yapısal ve uzun soluklu sorunlar (mesleki eğitim sistemi, teknoloji seviyesi, akademi-sanayi mevzuatı) olduğundan MVP kapsamının tek başına çözemeyeceği, ama görünürlük/yönlendirme yoluyla etkisini azaltabileceği alanlardır.
- **En önemli sınırlılık:** MARKA verisi 2018 tarihli. Bu bulguların 2026 itibarıyla hâlâ geçerli olup olmadığı güncel bir kaynakla (yeni bir MARKA/SATSO raporu, güncel bir anket veya doğrudan görüşme) doğrulanmamıştır. Bu depo, "muhtemel ihtiyaçların gerçek bir tarihsel kayda dayalı analizi" olarak okunmalı, "2026 durum tespiti" olarak değil.
- TÜİK verisi il değil bölge (TR42) düzeyindedir; Sakarya'ya özgü bir ayrıştırma bu analizde mevcut değildir.

## Önerilen Sonraki Adım

Bu bulguların güncelliğini doğrulamak için MARKA, SATSO veya Sakarya Teknokent ile 2026 tarihli yeni bir görüşme/anket yapılması, bu depodaki `data/` katmanına yeni bir kaynak olarak eklenmesi önerilir (bkz. README → Gelecek Geliştirmeler).
