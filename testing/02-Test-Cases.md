# Test Case'leri

## TC-01 (TS-01 — Pozitif) Geçerli bildirim oluşturma

| Adım | İşlem | Beklenen Sonuç |
|------|-------|-----------------|
| 1 | Kullanıcı girişi yapılır (üretici/KOBİ hesabı) | Kullanıcı panele yönlendirilir |
| 2 | "Yeni İhtiyaç Bildirimi" formu açılır | Form; kurum tipi, kategori, aciliyet, açıklama alanlarını gösterir |
| 3 | Kategori: "Ürün/Bilgi Görünürlüğü", ürün adı ve fiyat aralığı girilir, form gönderilir | Bildirim "Açık" durumunda oluşturulur, kayıt numarası döner |

## TC-02 (TS-02 — Negatif) Zorunlu alan eksik

| Adım | İşlem | Beklenen Sonuç |
|------|-------|-----------------|
| 1 | Form açılır | — |
| 2 | Kategori alanı boş bırakılıp form gönderilir | Sistem "Kategori zorunludur" hatası döner, kayıt oluşturulmaz |

## TC-03 (TS-03 — Negatif) Mükerrer bildirim engeli

| Adım | İşlem | Beklenen Sonuç |
|------|-------|-----------------|
| 1 | Kurum X, "İstihdam Eşleştirme" kategorisinde açık bir bildirime sahiptir (5 gün önce oluşturulmuş) | Ön koşul |
| 2 | Aynı kurum, aynı kategoride yeni bildirim oluşturmaya çalışır | Sistem "Bu kategoride 30 gün içinde açık bir bildiriminiz var" hatası döner |

## TC-04 (TS-04 — Pozitif) Panelde filtreleme

| Adım | İşlem | Beklenen Sonuç |
|------|-------|-----------------|
| 1 | Kurum temsilcisi panele giriş yapar | Açık bildirimler varsayılan olarak aciliyete göre sıralı listelenir |
| 2 | Kategori filtresi "Yerli Yazılım Görünürlüğü" seçilir | Yalnızca bu kategorideki açık bildirimler listelenir |

## TC-05 (TS-05 — Pozitif) Ürün görünürlüğü herkese açık listede

| Adım | İşlem | Beklenen Sonuç |
|------|-------|-----------------|
| 1 | Kategori "Ürün/Bilgi Görünürlüğü" ile bir bildirim oluşturulur | Bildirim oluşturulur |
| 2 | Herkese açık bilgi bankası sayfası ziyaret edilir | Bildirim, kurum kimliği gizlenmeden/ilgili detaylarla listede görünür (FR-06) |

## TC-06 (TS-06 — Pozitif) İstihdam eşleştirme otomatik yönlendirme

| Adım | İşlem | Beklenen Sonuç |
|------|-------|-----------------|
| 1 | Kategori "İstihdam Eşleştirme", pozisyon ve gerekli yetkinlik girilerek bildirim oluşturulur | Bildirim oluşturulur |
| 2 | Sistem kontrol edilir | Bildirim otomatik olarak üniversite/meslek okulu temsilcisi kuyruğuna düşer (FR-07) |

## TC-07 (TS-07 — Pozitif) Eşleştirme bildirimi

| Adım | İşlem | Beklenen Sonuç |
|------|-------|-----------------|
| 1 | Kurum temsilcisi bir bildirimi "Eşleştirildi" durumuna alır | Durum güncellenir |
| 2 | Sistem kontrol edilir | Bildirimi oluşturan kuruma e-posta gönderilir (FR-05) |
