# ArGe Köprü — Sakarya Arifiye Bölgesi Ar-Ge & Start-up/Scale-up İhtiyaç Analizi

> **Not (Önemli):** Bu depo, iş analistliği (Business Analyst) yetkinliklerini göstermek amacıyla hazırlanmış **kurgusal bir portföy projesidir**. İçindeki şirket adları, paydaş görüşmeleri ve veriler gerçek bir kuruma ait değildir; Sakarya Arifiye bölgesinde faaliyet gösterebilecek tipik bir Ar-Ge / start-up / scale-up şirketi profili baz alınarak **temsili (illustrative)** olarak oluşturulmuştur. Amaç, bölgedeki şirketlerin genel olarak karşılaşabileceği ihtiyaç ve boşlukları BA metodolojisiyle uçtan uca analiz etmektir.

## 1. Giriş

Sakarya'nın Arifiye ilçesi; Sakarya Üniversitesi'ne yakınlığı, OSB'lere ve lojistik koridorlara erişimi sayesinde Ar-Ge, start-up ve scale-up ölçeğindeki teknoloji şirketleri için potansiyel taşıyan bir bölgedir. Ancak bu şirketlerin nitelikli insan kaynağına, mentorluğa, test/laboratuvar altyapısına, finansmana ve doğru iş ortaklarına erişimi çoğunlukla dağınık, kişisel ağlara bağlı ve merkezi olmayan bir şekilde yürümektedir.

Bu proje; söz konusu ihtiyacı bir **iş analisti gözüyle** ele alır ve şu süreci uçtan uca gösterir: iş ihtiyacının analiz edilmesi → paydaş görüşmeleri → sektörel boşluk analizi → iş kuralları ve gereksinimlerin çıkarılması → çözüm önerisi (API tasarımı) → test senaryolarının hazırlanması.

## 2. Bu Projeyi Nasıl İncelemeli

Dokümanları aşağıdaki sırayla okumanız önerilir:

1. [`docs/Business-Request.md`](docs/Business-Request.md) — İş talebi nereden doğdu?
2. [`docs/Stakeholder-Interview-01-Arge-Sirketi-Yoneticisi.md`](docs/Stakeholder-Interview-01-Arge-Sirketi-Yoneticisi.md)
3. [`docs/Stakeholder-Interview-02-Startup-Kurucu-Ortagi.md`](docs/Stakeholder-Interview-02-Startup-Kurucu-Ortagi.md)
4. [`docs/Stakeholder-Interview-03-Scaleup-Operasyon-Direktoru.md`](docs/Stakeholder-Interview-03-Scaleup-Operasyon-Direktoru.md)
5. [`docs/Sector-Gap-Analysis.md`](docs/Sector-Gap-Analysis.md) — Bölgedeki sektörel boşluklar
6. [`docs/Business-Analysis-Document.md`](docs/Business-Analysis-Document.md) — As-Is/To-Be, iş kuralları, gereksinimler
7. [`testing/01-Test-Scenarios.md`](testing/01-Test-Scenarios.md)
8. [`testing/02-Test-Cases.md`](testing/02-Test-Cases.md)
9. [`testing/03-Test-Data.md`](testing/03-Test-Data.md)
10. [`api/openapi.yaml`](api/openapi.yaml) — Önerilen eşleştirme servisinin API tasarımı

## 3. İçindekiler

- [Proje Genel Bakış](#4-proje-genel-bakış)
- [Proje Kapsamı](#5-proje-kapsamı)
- [Örnek İş Kuralları](#6-örnek-iş-kuralları)
- [Repo Yapısı](#7-repo-yapısı)
- [İş Analizi Dokümanları](#8-i̇ş-analizi-dokümanları)
- [Test Dokümanları](#9-test-dokümanları)
- [Doküman İlişkileri](#10-doküman-ilişkileri)
- [Önerilen API](#11-önerilen-api)
- [Kullanılan Yöntem ve Araçlar](#12-kullanılan-yöntem-ve-araçlar)
- [Gelecek Geliştirmeler](#13-gelecek-geliştirmeler)
- [Geliştiren](#14-geliştiren)

## 4. Proje Genel Bakış

Sakarya Arifiye bölgesindeki Ar-Ge/start-up/scale-up şirketlerinin; mentorluk, nitelikli işgücü, test-laboratuvar altyapısı, finansman ve tedarikçi/iş ortağı bulma ihtiyaçlarını tek bir noktadan bildirebildiği ve bölgedeki mevcut kaynaklarla (üniversite, teknokent, kalkınma ajansı, diğer şirketler) eşleştirilebildiği bir **İhtiyaç Bildirimi ve Eşleştirme Platformu** (ArGe Köprü) için iş analizi süreci bu depoda uçtan uca belgelenmiştir.

## 5. Proje Kapsamı

Bu projede tamamlanan teslimatlar:

- [x] İş talebinin (business request) analiz edilmesi
- [x] 3 farklı paydaş persona ile görüşme dokümanları
- [x] Bölgesel sektörel boşluk analizi
- [x] As-Is / To-Be süreç analizi
- [x] İş kuralları ve fonksiyonel gereksinimler
- [x] Kullanıcı hikayeleri ve kabul kriterleri
- [x] Test senaryoları, test caseleri ve test verisi
- [x] Önerilen çözüm için OpenAPI tasarımı
- [x] Postman koleksiyonu (taslak)

## 6. Örnek İş Kuralları

- Bir ihtiyaç bildirimi; şirket türü (Ar-Ge / Start-up / Scale-up), ihtiyaç kategorisi (İnsan Kaynağı, Mentorluk, Altyapı, Finansman, Tedarikçi/İş Ortağı) ve aciliyet seviyesi belirtilmeden oluşturulamaz.
- Aynı şirket, aynı ihtiyaç kategorisinde 30 gün içinde yalnızca 1 açık bildirim oluşturabilir (spam/mükerrer bildirimi önlemek için).
- Eşleştirme motoru, ihtiyaç kategorisi ve bölge (Arifiye/Sakarya merkez/çevre ilçeler) eşleşmesine göre önceliklendirme yapar.
- Scale-up ölçeğindeki şirketlerin finansman ihtiyaçları otomatik olarak Kalkınma Ajansı temsilcisine bildirilir.

## 7. Repo Yapısı

```
sakarya-arge-startup-ihtiyac-analizi/
├── docs/
│   ├── Business-Request.md
│   ├── Stakeholder-Interview-01-Arge-Sirketi-Yoneticisi.md
│   ├── Stakeholder-Interview-02-Startup-Kurucu-Ortagi.md
│   ├── Stakeholder-Interview-03-Scaleup-Operasyon-Direktoru.md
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

## 8. İş Analizi Dokümanları

- **Business-Request.md**: Projenin ortaya çıkış nedeni ve üst seviye iş ihtiyacı.
- **Stakeholder-Interview-01/02/03**: Ar-Ge şirketi yöneticisi, start-up kurucu ortağı ve scale-up operasyon direktörü ile yapılan (kurgusal) görüşme notları.
- **Sector-Gap-Analysis.md**: Görüşmelerden ve genel bölgesel gözlemlerden derlenen sektörel boşluklar; her boşluk için etki ve öncelik değerlendirmesi.
- **Business-Analysis-Document.md**: As-Is/To-Be süreç akışları, iş kuralları, fonksiyonel/fonksiyonel olmayan gereksinimler, kullanıcı hikayeleri.

## 9. Test Dokümanları

- **01-Test-Scenarios.md**: MVP kapsamındaki "İhtiyaç Bildirimi Oluşturma ve Eşleştirme" akışı için yüksek seviye test senaryoları.
- **02-Test-Cases.md**: Senaryolardan türetilen adım adım test caseleri (pozitif/negatif).
- **03-Test-Data.md**: Test caselerinde kullanılacak örnek veri setleri.

## 10. Doküman İlişkileri

```
Business-Request
      │
      ▼
Stakeholder Interviews (01, 02, 03)
      │
      ▼
Sector-Gap-Analysis  ──────► Business-Analysis-Document
      │                              │
      │                              ▼
      │                     openapi.yaml (API tasarımı)
      │                              │
      ▼                              ▼
      └───────────────►  Test-Scenarios → Test-Cases → Test-Data
```

## 11. Önerilen API

`api/openapi.yaml` dosyası, ihtiyaç bildirimi oluşturma, listeleme ve eşleştirme için önerilen uç noktaları (endpoint) tanımlar. Bu, iş analizinin teknik ekibe nasıl aktarılacağını göstermek amacıyla eklenmiştir; gerçek bir implementasyon değildir.

## 12. Kullanılan Yöntem ve Araçlar

- İş analizi teknikleri: Paydaş görüşmesi, As-Is/To-Be analiz, Gap Analysis, MoSCoW önceliklendirme, Kullanıcı Hikayeleri
- Dokümantasyon: Markdown
- API tasarımı: OpenAPI 3.0
- Test yönetimi: Postman Collection (taslak)

## 13. Gelecek Geliştirmeler

- Gerçek paydaş görüşmeleriyle bölgedeki mevcut kurumların (teknokent, kalkınma ajansı, üniversite) doğrulanması
- Anket bazlı nicel ihtiyaç analizi eklenmesi
- MVP'nin düşük kodlu bir prototip (Figma/no-code) ile görselleştirilmesi

## 14. Geliştiren

Aslıhan Tokalak — İş Analizi Portföy Projesi
