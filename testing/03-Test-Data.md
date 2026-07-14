# Test Verisi

## Kurum Kayıtları (örnek — kurgusal test verisi)

| companyId | companyName | companyType | region |
|-----------|-------------|-------------|--------|
| C-001 | Örnek Üretici A.Ş. (kurgusal) | RD | Arifiye |
| C-002 | Örnek Yerli Yazılım Ltd. (kurgusal) | SOFTWARE | Sakarya Merkez |
| C-003 | Örnek Scale-up A.Ş. (kurgusal) | SCALEUP | Arifiye |

## İhtiyaç Bildirimi Kayıtları (örnek — kurgusal test verisi)

| requestId | companyId | category | urgency | status | createdAt |
|-----------|-----------|----------|---------|--------|-----------|
| R-1001 | C-001 | PRODUCT_VISIBILITY | HIGH | OPEN | 2026-06-20 |
| R-1002 | C-002 | SOFTWARE_VISIBILITY | MEDIUM | OPEN | 2026-06-21 |
| R-1003 | C-003 | EMPLOYMENT_MATCH | HIGH | AUTO_ROUTED | 2026-06-23 |
| R-1004 | C-001 | PRODUCT_VISIBILITY | HIGH | OPEN | 2026-07-15 *(TC-03 ihlal denemesi — 30 gün kuralı)* |

## Geçersiz Veri Örnekleri (negatif testler için)

| Alan | Geçersiz Değer | Beklenen Davranış |
|------|----------------|---------------------|
| category | boş (`""`) | 400 — "Kategori zorunludur" |
| companyType | `"UNKNOWN"` | 400 — "Geçersiz kurum tipi" |
| urgency | `"CRITICAL_X"` | 400 — "Geçersiz aciliyet seviyesi" |

> Not: Bu tablo, `data/processed/marka_sakarya_ihtiyac_matrisi_2018.csv` içindeki **gerçek** kategori adlarından esinlenerek üretilmiş **kurgusal test verisidir** — API/UI testlerinde kullanılmak üzeredir, gerçek kurum/şirket bilgisi içermez.
