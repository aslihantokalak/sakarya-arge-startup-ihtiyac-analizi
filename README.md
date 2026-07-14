# ArGe Köprü — Sakarya Bölgesi Ar-Ge & Start-up/Scale-up Sektörel İhtiyaç Analizi

> Bu repo, iş analistliği (Business Analyst) yetkinliklerini göstermek amacıyla hazırlanmış bir portföy projesidir. "İş talebi" anlatım çerçevesi (kim talep etti, hangi kurum adına) BA metodolojisini göstermek için kurgusaldır ve gerçek bir kurumu temsil etmez. **Ancak sektörel boşluk analizi artık gerçek, kaynağı belgelenmiş veriye dayanır**: TÜİK'in 2023 bölgesel Ar-Ge harcaması istatistiği ve MARKA'nın (Doğu Marmara Kalkınma Ajansı) 2018 Sakarya Yerel Paydaş Toplantısı raporu. Tüm kaynaklar, erişim tarihleri ve sınırlılıkları için bkz. [`data/SOURCES.md`](data/SOURCES.md). Test verileri (`testing/03-Test-Data.md`) ise API/UI testi amaçlı, kurgusal örnek verilerdir.

## 1. Giriş

Sakarya; Sakarya Üniversitesi'ne yakınlığı, OSB'lere ve lojistik koridorlara erişimi sayesinde Ar-Ge, start-up ve scale-up ölçeğindeki teknoloji şirketleri için potansiyel taşıyan bir bölgedir. TÜİK'in 2023 verisine göre Sakarya'nın da içinde bulunduğu TR42 bölgesi (Kocaeli, Sakarya, Düzce, Bolu, Yalova), Türkiye'nin toplam Ar-Ge harcamasının yalnızca %10,6'sını gerçekleştiriyor — Ankara (%29,7) ve İstanbul'un (%28,9) belirgin gerisinde. MARKA'nın 2018'de gerçek kurum temsilcileriyle yaptığı Sakarya paydaş toplantısında da bu durumun yapısal nedenleri (mesleki eğitim-sanayi uyumsuzluğu, akademi-sanayi işbirliği engelleri, dijital görünürlük eksikliği) doğrudan dile getirilmiştir.

Bu proje; söz konusu ihtiyacı bir **iş analisti ve veri analisti gözüyle** ele alır ve şu süreci uçtan uca gösterir: gerçek kaynaklardan veri toplama → sektörel boşluk analizi (betimsel istatistik) → iş kuralları ve gereksinimlerin çıkarılması → çözüm önerisi (API tasarımı) → test senaryolarının hazırlanması.

## 2. Bu Projeyi Nasıl İncelemeli

1. [`data/SOURCES.md`](data/SOURCES.md) — Kullanılan gerçek veri kaynakları, erişim tarihleri, sınırlılıklar
2. [`notebooks/sektorel_ihtiyac_analizi.ipynb`](notebooks/sektorel_ihtiyac_analizi.ipynb) — Betimsel analiz ve görselleştirme
3. [`docs/Business-Request.md`](docs/Business-Request.md) — İş talebi çerçevesi
4. [`docs/Sector-Gap-Analysis.md`](docs/Sector-Gap-Analysis.md) — Gerçek veriye dayalı sektörel boşluklar
5. [`docs/Business-Analysis-Document.md`](docs/Business-Analysis-Document.md) — As-Is/To-Be, iş kuralları, gereksinimler
6. [`testing/01-Test-Scenarios.md`](testing/01-Test-Scenarios.md) → [`02-Test-Cases.md`](testing/02-Test-Cases.md) → [`03-Test-Data.md`](testing/03-Test-Data.md)
7. [`api/openapi.yaml`](api/openapi.yaml) — Önerilen eşleştirme servisinin API tasarımı

## 3. İçindekiler

- [Proje Genel Bakış](#4-proje-genel-bakış)
- [Proje Kapsamı](#5-proje-kapsamı)
- [Örnek İş Kuralları](#6-örnek-iş-kuralları)
- [Repo Yapısı](#7-repo-yapısı)
- [Veri Katmanı](#8-veri-katmanı)
- [İş Analizi Dokümanları](#9-i̇ş-analizi-dokümanları)
- [Test Dokümanları](#10-test-dokümanları)
- [Doküman İlişkileri](#11-doküman-ilişkileri)
- [Önerilen API](#12-önerilen-api)
- [Kullanılan Yöntem ve Araçlar](#13-kullanılan-yöntem-ve-araçlar)
- [Gelecek Geliştirmeler](#14-gelecek-geliştirmeler)
- [Geliştiren](#15-geliştiren)

## 4. Proje Genel Bakış

Gerçek kaynaklardan (TÜİK, MARKA) tespit edilen sektörel boşluklara dayanarak; Sakarya bölgesindeki Ar-Ge/start-up/scale-up kurumlarının ürün/bilgi görünürlüğü, istihdam eşleştirme ve yerli yazılım görünürlüğü ihtiyaçlarını tek bir noktadan bildirebildiği ve bölgedeki mevcut kaynaklarla (üniversite, teknokent, kalkınma ajansı) eşleştirilebildiği bir **İhtiyaç Bildirimi ve Eşleştirme Platformu** (ArGe Köprü) için iş analizi süreci bu depoda uçtan uca belgelenmiştir.

## 5. Proje Kapsamı

Bu projede tamamlanan teslimatlar:

- [x] Gerçek, kaynağı belgelenmiş veri toplama (TÜİK, MARKA)
- [x] Pandas ile betimsel istatistik ve görselleştirme (Jupyter notebook)
- [x] İş talebinin (business request) analiz edilmesi
- [x] Gerçek veriye dayalı sektörel boşluk analizi
- [x] As-Is / To-Be süreç analizi
- [x] İş kuralları ve fonksiyonel gereksinimler (gerçek bulgulara izlenebilir şekilde bağlanmış)
- [x] Kullanıcı hikayeleri ve kabul kriterleri
- [x] Test senaryoları, test caseleri ve test verisi
- [x] Önerilen çözüm için OpenAPI tasarımı
- [x] Postman koleksiyonu (taslak)

## 6. Örnek İş Kuralları

- Bir ihtiyaç bildirimi; kurum türü, ihtiyaç kategorisi (Ürün/Bilgi Görünürlüğü, İstihdam Eşleştirme, Yerli Yazılım Görünürlüğü, Mesleki Eğitim/Danışmanlık, Akademi-Sanayi İşbirliği) ve aciliyet seviyesi belirtilmeden oluşturulamaz.
- Aynı kurum, aynı ihtiyaç kategorisinde 30 gün içinde yalnızca 1 açık bildirim oluşturabilir.
- "Ürün/Bilgi Görünürlüğü" kategorisindeki bildirimler herkese açık listelenir (MARKA raporu Tedbir 3).
- "İstihdam Eşleştirme" kategorisindeki bildirimler otomatik olarak üniversite/meslek okulu temsilcisine yönlendirilir (MARKA raporu Tedbir 4).

## 7. Repo Yapısı

```
sakarya-arge-startup-ihtiyac-analizi/
├── data/
│   ├── raw/
│   │   └── marka_2018_sakarya_paydas_raporu.pdf
│   ├── processed/
│   │   ├── tuik_bolgesel_arge_harcamasi_2023.csv
│   │   └── marka_sakarya_ihtiyac_matrisi_2018.csv
│   └── SOURCES.md
├── notebooks/
│   └── sektorel_ihtiyac_analizi.ipynb
├── docs/
│   ├── Business-Request.md
│   ├── Sector-Gap-Analysis.md
│   └── Business-Analysis-Document.md
├── testing/
│   ├── 01-Test-Scenarios.md
│   ├── 02-Test-Cases.md
│   ├── 03-Test-Data.md
│   └── postman/
│       └── ArGe-Kopru-API.postman_collection.json
├── screenshots/
│   └── README.md
├── api/
│   └── openapi.yaml
├── .gitignore
└── README.md
```

## 8. Veri Katmanı

- **data/raw/**: Arşivlenen kaynak belge (MARKA 2018 raporu, orijinal PDF).
- **data/processed/**: pandas ile okunabilir CSV'ler — TÜİK bölgesel Ar-Ge harcaması ve MARKA ihtiyaç matrisi.
- **data/SOURCES.md**: Her veri noktası için kaynak URL, erişim tarihi ve güvenilirlik/sınırlılık notu (veri analizinde şeffaflık için zorunlu).
- **notebooks/**: CSV'leri yükleyip betimsel istatistik/görselleştirme yapan Jupyter notebook.

## 9. İş Analizi Dokümanları

- **Business-Request.md**: Projenin ortaya çıkış çerçevesi (kurgusal anlatım + gerçek kaynak referansları).
- **Sector-Gap-Analysis.md**: TÜİK ve MARKA verisine dayalı, kaynak sayfası referanslı sektörel boşluk matrisi.
- **Business-Analysis-Document.md**: As-Is/To-Be süreç akışları, gerçek boşluklara (G4/G5/G7) izlenebilir gereksinimler, iş kuralları, kullanıcı hikayeleri.

## 10. Test Dokümanları

- **01-Test-Scenarios.md**: MVP kapsamındaki akış için yüksek seviye test senaryoları.
- **02-Test-Cases.md**: Senaryolardan türetilen adım adım test caseleri (pozitif/negatif).
- **03-Test-Data.md**: Test caselerinde kullanılacak kurgusal örnek veri setleri (gerçek kategori adlarıyla).

## 11. Doküman İlişkileri

```
data/SOURCES.md ──► data/processed/*.csv ──► notebooks/sektorel_ihtiyac_analizi.ipynb
                                │
                                ▼
Business-Request ──► Sector-Gap-Analysis ──► Business-Analysis-Document
                                                      │
                                                      ▼
                                             openapi.yaml (API tasarımı)
                                                      │
                                                      ▼
                              Test-Scenarios → Test-Cases → Test-Data
```

## 12. Önerilen API

`api/openapi.yaml` dosyası, ihtiyaç bildirimi oluşturma, listeleme ve eşleştirme için önerilen uç noktaları tanımlar. Kategori enum'u, MARKA raporunda tespit edilen gerçek ihtiyaç kategorilerine dayanır. Bu, iş analizinin teknik ekibe nasıl aktarılacağını göstermek amacıyla eklenmiştir; gerçek bir implementasyon değildir.

## 13. Kullanılan Yöntem ve Araçlar

- İş analizi teknikleri: As-Is/To-Be analiz, Gap Analysis, MoSCoW önceliklendirme, Kullanıcı Hikayeleri
- Veri analizi: pandas, matplotlib (bkz. `notebooks/`)
- Dokümantasyon: Markdown
- API tasarımı: OpenAPI 3.0
- Test yönetimi: Postman Collection (taslak)

## 14. Gelecek Geliştirmeler

- MARKA raporu 2018 tarihli; MARKA, SATSO veya Sakarya Teknokent ile 2026 tarihli güncel bir görüşme/anket yapılarak bulguların güncelliğinin doğrulanması
- TÜİK'in tam 26 bölgelik Ar-Ge harcaması tablosunun data.tuik.gov.tr'den indirilip analize eklenmesi
- MVP'nin düşük kodlu bir prototip (Figma/no-code) ile görselleştirilmesi

## 15. Geliştiren

Aslıhan Tokalak — İş Analizi & Veri Analizi Portföy Projesi
