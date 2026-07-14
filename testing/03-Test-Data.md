# Test Verisi

## Şirket Kayıtları (örnek)

| companyId | companyName | companyType | region |
|-----------|-------------|-------------|--------|
| C-001 | Örnek Ar-Ge A.Ş. (kurgusal) | RD | Arifiye |
| C-002 | Örnek Start-up Ltd. (kurgusal) | STARTUP | Sakarya Merkez |
| C-003 | Örnek Scale-up A.Ş. (kurgusal) | SCALEUP | Arifiye |

## İhtiyaç Bildirimi Kayıtları (örnek)

| requestId | companyId | category | subCategory | urgency | status | createdAt |
|-----------|-----------|----------|-------------|---------|--------|-----------|
| R-1001 | C-001 | INFRASTRUCTURE | TEST_LAB | HIGH | OPEN | 2026-06-20 |
| R-1002 | C-002 | MENTORSHIP | PRODUCT_MARKET_FIT | MEDIUM | OPEN | 2026-06-21 |
| R-1003 | C-003 | FUNDING | GROWTH_LOAN | HIGH | AUTO_ROUTED | 2026-06-23 |
| R-1004 | C-001 | INFRASTRUCTURE | TEST_LAB | HIGH | OPEN | 2026-07-15 *(TC-03 ihlal denemesi — 30 gün kuralı)* |

## Geçersiz Veri Örnekleri (negatif testler için)

| Alan | Geçersiz Değer | Beklenen Davranış |
|------|----------------|---------------------|
| category | boş (`""`) | 400 — "Kategori zorunludur" |
| companyType | `"UNKNOWN"` | 400 — "Geçersiz şirket tipi" |
| urgency | `"CRITICAL_X"` | 400 — "Geçersiz aciliyet seviyesi" |
