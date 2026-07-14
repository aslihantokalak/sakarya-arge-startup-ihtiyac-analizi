# İş Analizi Dokümanı (Business Analysis Document)

## 1. Amaç

`Sector-Gap-Analysis.md` içinde tespit edilen Must Have boşlukları (G1, G2, G6) MVP kapsamında çözecek bir **İhtiyaç Bildirimi ve Eşleştirme Platformu** (ArGe Köprü) için as-is/to-be süreç analizi, iş kuralları ve gereksinimlerin tanımlanması.

## 2. As-Is Süreç (Mevcut Durum)

```
Şirket ihtiyaç fark eder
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

**Sorunlar:** Kayıt yok → önceliklendirme yok → tekrarlayan talepler görünmez → kurum kaynak planlaması yapamaz.

## 3. To-Be Süreç (Önerilen)

```
Şirket platforma ihtiyaç bildirimi girer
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

| ID | Gereksinim | Öncelik |
|----|------------|---------|
| FR-01 | Sistem, şirketin şirket tipi (Ar-Ge/Start-up/Scale-up) bilgisini kayıt sırasında alabilmelidir | Must |
| FR-02 | Sistem, ihtiyaç bildirimi oluşturma formunda kategori (İK, Mentorluk, Altyapı, Finansman, Tedarikçi) seçimini zorunlu kılmalıdır | Must |
| FR-03 | Sistem, aynı şirketin aynı kategoride 30 gün içinde birden fazla açık bildirim oluşturmasını engellemelidir | Must |
| FR-04 | Sistem, kurum temsilcisinin tüm açık bildirimleri kategori/aciliyet bazında filtreleyip listeleyebildiği bir panel sunmalıdır | Must |
| FR-05 | Sistem, bir bildirim "eşleştirildi" durumuna geçtiğinde şirkete bildirim (e-posta) göndermelidir | Should |
| FR-06 | Sistem, finansman kategorisindeki scale-up bildirimlerini otomatik olarak Kalkınma Ajansı temsilcisine yönlendirmelidir | Should |

## 5. Fonksiyonel Olmayan Gereksinimler

- **Kullanılabilirlik:** Form doldurma süresi 3 dakikayı aşmamalı (paydaş geri bildirimi: "basit olsun")
- **Güvenilirlik:** Platform, tanımlı kurumlarla (teknokent, kalkınma ajansı) ilişkilendirilmeli; genel bir ilan panosu izlenimi vermemeli
- **Erişilebilirlik:** Mobil tarayıcıdan da kullanılabilir olmalı (küçük ekip/şirketlerde masaüstü her zaman erişilebilir değil)

## 6. Kullanıcı Hikayeleri (User Stories)

- **US-01:** Bir Ar-Ge şirketi yöneticisi olarak, test/laboratuvar ihtiyacımı bildirebilmek istiyorum ki uygun bir tesise yönlendirileyim.
  - *Kabul Kriteri:* Kategori "Altyapı" seçildiğinde alt kategori olarak "Test/Laboratuvar Türü" alanı zorunlu gösterilir.
- **US-02:** Bir start-up kurucusu olarak, mentor ihtiyacımı bölge/sektör bilgisiyle birlikte bildirmek istiyorum ki bana uygun bir mentor önerilsin.
  - *Kabul Kriteri:* "Mentorluk" kategorisinde sektör alanı seçilmeden form gönderilemez.
- **US-03:** Kurum temsilcisi olarak, açık bildirimleri aciliyete göre sıralı görmek istiyorum ki en kritik ihtiyaca önce yanıt verebileyim.
  - *Kabul Kriteri:* Panelde varsayılan sıralama "aciliyet: yüksek → düşük" olmalı.

## 7. İş Kuralları (Business Rules)

Bkz. ana [README.md](../README.md#6-örnek-iş-kuralları) — özet:

1. Zorunlu alanlar: şirket tipi, kategori, aciliyet
2. 30 gün içinde aynı kategori için tekilleştirme kuralı
3. Bölge bazlı önceliklendirme (Arifiye > Sakarya merkez > çevre ilçeler)
4. Scale-up + finansman kombinasyonunda otomatik yönlendirme

## 8. Kapsam Dışı (Out of Scope)

- Ödeme/finansman transferi (yalnızca yönlendirme yapılır)
- Uluslararası mentor/yatırımcı ağı entegrasyonu
- Otomatik sözleşme/hukuki süreç yönetimi
