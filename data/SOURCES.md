# Veri Kaynakları

Bu depodaki gerçek veriler için kaynak, erişim tarihi ve güvenilirlik notları.

## 1. TÜİK — Araştırma-Geliştirme Faaliyetleri Araştırması, 2023

- **Kaynak:** Türkiye İstatistik Kurumu (TÜİK), "Araştırma-Geliştirme (Ar-Ge) Faaliyetleri Araştırması, 2023" bülteni
- **URL:** https://data.tuik.gov.tr/Bulten/Index?p=Arastirma-Gelistirme-Faaliyetleri-Arastirmasi-2022-49408
- **Erişim tarihi:** 2026-07-14
- **Dosya:** [`processed/tuik_bolgesel_arge_harcamasi_2023.csv`](processed/tuik_bolgesel_arge_harcamasi_2023.csv)
- **İçerik:** 2023 yılında Ar-Ge harcamasının bölgesel dağılımında ilk 3 bölge: TR51 (Ankara) %29,7, TR10 (İstanbul) %28,9, **TR42 (Kocaeli, Sakarya, Düzce, Bolu, Yalova) %10,6**.
- **Sınırlılık:** Bu bülten özetinde yalnızca ilk 3 bölgenin payı raporlanmıştır; 26 bölgenin tam dağılımı için TÜİK Veri Portalı'ndaki (data.tuik.gov.tr) ham tablonun ayrıca indirilmesi gerekir. Ayrıca **TR42, 5 ili kapsayan bir bölgedir** — Sakarya iline özgü ayrıştırılmış bir rakam bu bültende yer almamaktadır. Bu nedenle veri, "Sakarya'nın kendisi" için değil, "Sakarya'nın da içinde olduğu bölge" için bir gösterge olarak okunmalıdır.

## 2. MARKA — 11. Kalkınma Planı Sakarya Yerel Paydaş Toplantıları Sonuç Raporu (Mart 2018)

- **Kaynak:** Doğu Marmara Kalkınma Ajansı (MARKA), Planlama Programlama ve Koordinasyon Birimi
- **URL:** https://www.marka.org.tr/wp-content/uploads/2022/06/On-Birinci-Kalkinma-Plani-Sakarya-Yerel-Paydas%CC%A7-Toplantilari-Raporu.pdf
- **Erişim tarihi:** 2026-07-14
- **Arşivlenen dosya:** [`raw/marka_2018_sakarya_paydas_raporu.pdf`](raw/marka_2018_sakarya_paydas_raporu.pdf)
- **İşlenmiş veri:** [`processed/marka_sakarya_ihtiyac_matrisi_2018.csv`](processed/marka_sakarya_ihtiyac_matrisi_2018.csv)
- **İçerik:** 14 Şubat 2018'de Sakarya'da (Sakarya Valiliği ve Büyükşehir Belediyesi işbirliğiyle, 210 katılımcıyla) gerçekleştirilen geniş katılımlı yerel paydaş toplantısının "Teknolojiye Dayalı Rekabetçi ve Yenilikçi Üretim" (s. 24-27) ve "Bilgi ve İletişim Teknolojileri" (s. 28-30) masalarının çıktıları. Katılımcılar arasında SAMİB, Karasu OSB, MÜSİAD Sakarya, Sakarya Üniversitesi Teknoloji Fakültesi, KOSGEB Sakarya Müdürlüğü, Optimum STU ve Optimak gibi gerçek kurum/şirket temsilcileri yer almıştır (bkz. rapor Tablo 6, s. 27).
- **Sınırlılık:** Rapor **2018 tarihlidir** (8 yıl önce) — güncel rakamsal veri içermez, dönemin niteliksel öncelik/ihtiyaç tespitlerini yansıtır. Mesleki eğitim-sanayi uyumsuzluğu ve akademi-sanayi işbirliği engelleri gibi yapısal sorunlar uzun soluklu olduğu için gösterge niteliğinde kabul edilmiştir, ancak 2026 itibarıyla güncellenip güncellenmediği doğrulanmamıştır.

## Doğrulanamadığı için kullanılmayan veriler

- **Sakarya Teknokent firma sayısı/sektör dağılımı:** Web araması bir özet olarak "126 firma, 20 sektör" rakamını döndürdü, ancak kaynak sayfaya (sakaryateknokent.com/firmalar) doğrudan erişim (WebFetch) 403 hatası verdi ve rakam doğrulanamadı. Bu depoda kullanılmamıştır.
- **Gerçek zamanlı iş ilanı verisi (Kariyer.net/LinkedIn):** Bot koruması nedeniyle erişilemedi; bu analiz kapsamına dahil edilmemiştir.
