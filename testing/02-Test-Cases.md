# Test Case'leri

## TC-01 (TS-01 — Pozitif) Geçerli bildirim oluşturma

| Adım | İşlem | Beklenen Sonuç |
|------|-------|-----------------|
| 1 | Kullanıcı girişi yapılır (Ar-Ge şirketi hesabı) | Kullanıcı panele yönlendirilir |
| 2 | "Yeni İhtiyaç Bildirimi" formu açılır | Form; şirket tipi, kategori, aciliyet, açıklama alanlarını gösterir |
| 3 | Kategori: "Altyapı", Alt kategori: "Test/Laboratuvar", Aciliyet: "Yüksek" seçilir, form gönderilir | Bildirim "Açık" durumunda oluşturulur, kayıt numarası döner |

## TC-02 (TS-02 — Negatif) Zorunlu alan eksik

| Adım | İşlem | Beklenen Sonuç |
|------|-------|-----------------|
| 1 | Form açılır | — |
| 2 | Kategori alanı boş bırakılıp form gönderilir | Sistem "Kategori zorunludur" hatası döner, kayıt oluşturulmaz |

## TC-03 (TS-03 — Negatif) Mükerrer bildirim engeli

| Adım | İşlem | Beklenen Sonuç |
|------|-------|-----------------|
| 1 | Şirket X, "Mentorluk" kategorisinde açık bir bildirime sahiptir (5 gün önce oluşturulmuş) | Ön koşul |
| 2 | Aynı şirket, aynı kategoride yeni bildirim oluşturmaya çalışır | Sistem "Bu kategoride 30 gün içinde açık bir bildiriminiz var" hatası döner |

## TC-04 (TS-04 — Pozitif) Panelde filtreleme

| Adım | İşlem | Beklenen Sonuç |
|------|-------|-----------------|
| 1 | Kurum temsilcisi panele giriş yapar | Açık bildirimler varsayılan olarak aciliyete göre sıralı listelenir |
| 2 | Kategori filtresi "İnsan Kaynağı" seçilir | Yalnızca İK kategorisindeki açık bildirimler listelenir |

## TC-05 (TS-05 — Pozitif) Scale-up finansman otomatik yönlendirme

| Adım | İşlem | Beklenen Sonuç |
|------|-------|-----------------|
| 1 | Şirket tipi "Scale-up", kategori "Finansman" seçilerek bildirim oluşturulur | Bildirim oluşturulur |
| 2 | Sistem kontrol edilir | Bildirim otomatik olarak Kalkınma Ajansı temsilcisi kuyruğuna düşer (FR-06) |

## TC-06 (TS-06 — Pozitif) Eşleştirme bildirimi

| Adım | İşlem | Beklenen Sonuç |
|------|-------|-----------------|
| 1 | Kurum temsilcisi bir bildirimi "Eşleştirildi" durumuna alır | Durum güncellenir |
| 2 | Sistem kontrol edilir | Bildirimi oluşturan şirkete e-posta gönderilir (FR-05) |
