# Bütçe Hesaplayıcı — Kademeli Geliştirme Planı (Dikey Dilimli + Test Kapılı)

Bu belge, [yazilim-mimarisi.md](yazilim-mimarisi.md) mimarisine ve [karar-sorulari.md](karar-sorulari.md) kararlarına göre hazırlanmış **kademeli, dikey dilimli ve otomatik test kapılı** geliştirme yol haritasıdır.

> **Kalıcılık Kuralı (Zorunlu Test Kapısı):** Hiçbir adım, kendi **Zorunlu Test Kapısı**ndaki otomatik testlerin tamamından **ve** önceki adımların tüm regresyon testlerinden hatasız geçmeden tamamlandı (`[x]`) olarak işaretlenmez ve bir sonraki adıma geçilmez.

---

## Otomatik Test Mimarisi (4 Katman)

| Katman | Araçlar | Kapsam | Çalıştırma |
| :--- | :--- | :--- | :--- |
| **1. Birim Testleri (Unit)** | `pytest` | Saf `Decimal` hesaplama motoru, tarih/takvim yardımcıları, `respx` mock'lu piyasa adaptörleri | Her adımda, internetsiz, < 2 sn |
| **2. API & DB Entegrasyon** | `pytest` + `pytest-asyncio` + `httpx.AsyncClient` + izole test PostgreSQL | Tüm REST uç noktaları, transaction atomikliği, Dönem Kilidi (`409`), çok aylı kapanışlar | Her adımda, izole test şeması |
| **3. Frontend Bileşen** | `Vitest` + `React Testing Library` | TRY parasal formatlama, form validasyonları, sihirbaz durum geçişleri | Frontend adımlarında |
| **4. Uçtan Uca Tarayıcı (E2E)** | `Playwright` | Gerçek tarayıcıda kullanıcı akışlarının uçtan uca otomatik tıklama ve doğrulaması | UI içeren her adımda |
| **Ek: Canlı Piyasa Duman** | `pytest -m live` | TEFAS, Yahoo Finance, TCMB, Binance canlı sözleşme kontrolü (varsayılan koşuma dahil değil, ayrı etiketli) | Adaptör adımlarında & istendiğinde |

* **Tek Komut Çalıştırıcı:** `scripts/test-all.ps1` (tüm internetsiz birim + entegrasyon + Vitest + Playwright regresyon testlerini sırayla koşar; herhangi bir hata varsa sıfırdan farklı çıkış kodu döner).

---

## Genel İlerleme Özeti

| Faz | Başlık | Çıktı (Ekranda Ne Görürsünüz?) | Durum |
| :--- | :--- | :--- | :--- |
| **Faz 1** | Çalışan En Basit Çekirdek (Uçtan Uca Manuel MVP) | Varlık + işlem gir, enflasyon ve fiyatı elle girip ayı kapat, 80/20 sonucunu gör | Planlandı |
| **Faz 2** | Tam Muhasebe Kuralları ve Güvenli Kapanış | Temettü/faiz/kupon, çekilebilir harcama bakiyesi, dış kaynak alım kısayolu, önizleme→kilitleme ve dönem kilidi | Planlandı |
| **Faz 3** | Otomatik Ay Sonu Fiyat Adaptörleri (3A → 3B → 3C) | BIST, ABD, ETF, Altın, Döviz, TEFAS, Kripto fiyatları otomatik gelir; Eurobond manuel girilir | Planlandı |
| **Faz 4** | Dashboard, Grafikler ve Yedekleme | Güncel portföy görünümü, anapara vs portföy grafikleri, tek tıkla JSON/SQL yedek | Planlandı |
| **Faz 5** | Otomatik Enflasyon (TCMB EVDS) ve İleri Özellikler | Aylık TÜFE otomatik çekilir, taslak hazırlanır; isteğe bağlı CSV/restore | Beklemede |

---

## Faz 1 — Çalışan En Basit Çekirdek (Uçtan Uca Manuel MVP)

**Durum:** Planlandı  
**Amaç:** Harici piyasa API'lerine bağımlı olmadan; sistemin iskeletini kurmak ve temel hesaplama motorunu (High-Water Mark + Modified Dietz + İlk Ay Kıst + 80/20) ilk günden tam otomatik testlerle ve çalışan arayüzle doğrulamak.

### Adım 1.1 — Altyapı İskeleti, Veritabanı ve Test Altyapısı
- [ ] `docker-compose.yml` (`postgres:16`, `redis:7`, `backend`, `frontend` — yalnızca `127.0.0.1`)
- [ ] `backend/` FastAPI + SQLAlchemy 2.0 (async) + Alembic + `pytest` / `pytest-asyncio` / `httpx` kurulumu
- [ ] İzole test veritabanı fixture'ı (`conftest.py` — her testte temiz rollback/truncate)
- [ ] Çekirdek tablolar ve ilk migration: `app_config`, `assets`, `transactions`, `inflation_records`, `price_snapshots`, `monthly_valuations`, `monthly_valuation_items`
- [ ] Başlangıç seed verisi (`TRY`, `USD`, `EUR` nakit varlıkları)
- [ ] `scripts/test-all.ps1` tek komut test çalıştırıcı iskeleti

**Zorunlu Test Kapısı (Adım 1.1):**
- [ ] `test_health_endpoint`: FastAPI `/health` `200 OK` ve DB bağlantı kontrolü geçiyor.
- [ ] `test_migrations_upgrade_downgrade`: Alembic migration'ları sıfır veritabanına temiz uygulanıp geri alınabiliyor.
- [ ] `test_db_constraints`: `app_config` tek satır kısıtı (`CHECK id=1`), `assets(symbol, asset_type)` benzersizlik kısıtı ve `NUMERIC` hassasiyetinin (`Decimal` gidip `Decimal` dönmesi) doğrulandığı DB testleri geçiyor.

---

### Adım 1.2 — Saf Finansal Hesaplama Motoru (`app/domain/`)
- [ ] Zorunlu `Decimal` tabanlı hesaplama (`float` girişini reddeden tip/guard kontrolü, nihai çıktıda `ROUND_HALF_UP`)
- [ ] High-Water Mark (`B_t`) korunmuş anapara tabanı
- [ ] Gün ağırlıklı Modified Dietz dış nakit akışı ($w_i = \frac{D - d_i + 1}{D}$)
- [ ] İlk ay kıst (pro-rata) enflasyon davranışı ($B_0 = 0$ birleşik formül)
- [ ] Çekilebilir Harcama Bakiyesi (`U_t`) ve sabit `%80 Harcama / %20 Yatırım` dağıtımı

**Zorunlu Test Kapısı (Adım 1.2 — `pytest` Birim Testleri, %100 Domain Kapsamı):**
- [ ] `test_positive_real_return_80_20_split`: Pozitif reel getiride %80 harcama, %20 yatırım ve $B_t + U_t = V_t$ muhasebe denkliği.
- [ ] `test_negative_return_and_hwm_recovery`: Zararlı ayda harcama `0`, $B_t = V_{\text{hedef}}$; sonraki ay kısmi toparlanmada (taban altındayken) harcama hâlâ `0`; taban aşıldığında yalnızca aşan kısım üzerinden 80/20.
- [ ] `test_modified_dietz_mid_month_cash_flows`: Ay başı, ay ortası ve ay sonu `CASH_IN` / `CASH_OUT` gün ağırlıklarının kesin doğrulanması.
- [ ] `test_first_partial_month_prorata`: Ayın 18'inde başlayan ilk portföyde $14/31$ kıst enflasyon, ayın 1'inde başlayan portföyde tam enflasyon.
- [ ] `test_spendable_pool_no_double_counting`: `SPEND_WITHDRAWAL` yapıldığında (tam, kısmi ve hiç çekilmeme durumlarında) çifte düşüm veya hayali kâr oluşmadığının kanıtı.
- [ ] `test_decimal_rounding_and_float_rejection`: `ROUND_HALF_UP` sınır değerleri (`0.005`), kuruş kaybı olmaması (`harcama + yatırım == R_reel`) ve `float` verildiğinde hata fırlatılması.

---

### Adım 1.3 — Minimal API + Minimal Arayüz (Manuel Fiyat & Enflasyon ile Ay Kapatma)
- [ ] `backend`: Basit varlık ekleme/listeleme (`GET/POST /api/v1/assets`), işlem ekleme/listeleme (`GET/POST /api/v1/transactions`)
- [ ] `backend`: Manuel fiyat + manuel enflasyon ile ay kapatma (`POST /api/v1/valuations/{period}/close`) ve geçmiş listeleme (`GET /api/v1/valuations`)
- [ ] `frontend`: Next.js (TypeScript) + Tailwind CSS + `Vitest` + `Playwright` kurulumu
- [ ] `frontend`: Sade 3 ekran/sekme — **Varlıklar**, **İşlem Ekle**, **Ay Kapat (Manuel) & Sonuçlar**

**Zorunlu Test Kapısı (Adım 1.3):**
- [ ] **API Entegrasyon (`pytest`):** Varlık oluşturma → `CASH_IN` + `BUY` → manuel fiyat ve enflasyon ile ay kapatma → `GET /valuations` sonucunun domain formülüyle birebir eşleşmesi ve JSON parasal alanların `string` dönmesi.
- [ ] **Frontend Birim (`Vitest`):** TRY para formatlayıcı ve temel form doğrulama testleri.
- [ ] **E2E (`Playwright`):** Tarayıcıda yeni varlık ekleme → işlem girme → enflasyon ve fiyatı elle yazıp ayı kapatma → ekranda `%80 Harcama`, `%20 Yatırım` ve `Korunan Taban` rakamlarının görünmesi.
- [ ] **Regresyon:** `scripts/test-all.ps1` tamamen yeşil.

---

## Faz 2 — Tam Muhasebe Kuralları ve Güvenli Kapanış

**Durum:** Planlandı  
**Amaç:** Manuel MVP'yi gerçek hayattaki tüm portföy hareketlerine (temettü/faiz/kupon, harcama çekimi, dış kaynak alımı) ve geri alınamaz ay kilidine hazır hale getirmek.

### Adım 2.1 — Gelişmiş İşlem Defteri ve Koruma Kuralları
- [ ] `DIVIDEND`, `INTEREST`, `COUPON` (portföy içi gelir — $CF_{\text{adj}}$ etkilemez, nakit bakiyesini artırır)
- [ ] `SPEND_WITHDRAWAL` (yalnızca `spendable_budget_balance` havuzundan düşer; aşım kontrolü ile)
- [ ] *"Dış kaynaktan alım"* kısayolu (tek formdan atomik `CASH_IN` + `BUY` çifti oluşturma, `linked_tx_id`)
- [ ] **Dönem Kilidi (Immutability Guard):** Kapanmış ay ve öncesine işlem ekleme/silme girişiminde `409 Conflict`
- [ ] Açık dönemdeki işlemler için silme (`DELETE /api/v1/transactions/{id}` — bağlı çift varsa birlikte siler)

**Zorunlu Test Kapısı (Adım 2.1):**
- [ ] **API Entegrasyon (`pytest`):**
  - `test_dividend_interest_coupon_not_external_cashflow`: Temettü/faiz/kupon gelirlerinin portföy getirisini artırdığı ama $CF_{\text{adj}}$ içine girmediği.
  - `test_external_funded_buy_atomic_pair`: Dış kaynaklı `BUY` işleminin tek transaction'da `CASH_IN` + `BUY` oluşturduğu ve silindiğinde ikisinin birden temizlendiği.
  - `test_spend_withdrawal_limit_enforced`: Çekilebilir bakiye (`U_t`) üstündeki `SPEND_WITHDRAWAL` isteğinin `422/400` ile reddedildiği.
  - `test_closed_period_immutability_guard`: Kapanmış ay ve öncesine `POST/DELETE /transactions` isteklerinin `409 Conflict` döndürdüğü.
- [ ] **Regresyon:** `scripts/test-all.ps1` tamamen yeşil.

---

### Adım 2.2 — İki Aşamalı Güvenli Ay Kapanış Sihirbazı (Önizleme → Kilitle)
- [ ] `POST /api/v1/valuations/{period}/preview`: Veritabanını kilitlemeden pozisyon, fiyat, reel getiri ve 80/20 önizlemesi üretir
- [ ] `GET /api/v1/valuations/{period}`: Varlık bazlı kırılım (`monthly_valuation_items`)
- [ ] `frontend`: İki adımlı **Ay Kapanış Sihirbazı** (Önizle → Eksik işlem/fiyat kontrolü → **"Dönemi Onayla ve Kapat"**)

**Zorunlu Test Kapısı (Adım 2.2):**
- [ ] **API Entegrasyon (`pytest`):**
  - `test_preview_does_not_mutate_or_lock`: Önizleme çağrısının DB'de kilit oluşturmadığı, işlem eklenip tekrar önizleme alındığında yeni sonucun yansıdığı.
  - `test_multi_month_lifecycle_e2e_api`: 3 ardışık ay (kârlı ay → harcama çekimi + temettü → zararlı ay + HWM → toparlanma ayı) senaryosunun tüm ara bakiyeler ve `monthly_valuation_items` kırılımıyla doğrulanması.
  - `test_close_period_idempotency_and_order`: Aynı dönemin ikinci kez kapatılmasının ve önceki ay kapanmadan sonraki ayın kapatılmasının reddedilmesi.
- [ ] **Frontend Birim (`Vitest`):** Sihirbaz adım geçişleri ve kilitli dönem uyarı metinleri.
- [ ] **E2E (`Playwright`):** Önizleme al → onaylayıp kapat → kilitli aya işlem eklemeye çalış (hata mesajını doğrula) → harcama çıkışı kaydet → sonraki ayı kapat.
- [ ] **Regresyon:** `scripts/test-all.ps1` tamamen yeşil.

---

## Faz 3 — Otomatik Ay Sonu Fiyat Adaptörleri (Kaynak Bazlı Kademeli)

**Durum:** Planlandı  
**Amaç:** Ay sonu kapanış fiyatlarını ücretsiz kaynaklardan otomatik çekmek; her adaptörü önce mock HTTP testleriyle deterministik olarak, ardından opsiyonel canlı sözleşme testiyle doğrulamak.

### Adım 3A — Ortak Adaptör Çekirdeği + TCMB Kur + Altın + Yahoo Finance (BIST, ABD, ETF)
- [ ] Ortak `MarketDataProvider` arayüzü (`get_closing_price(symbol, target_date) -> PriceQuote`)
- [ ] Tatil/hafta sonu için `[target_date - 7 gün, target_date]` geriye dönük son işlem günü kapanışı (`target_date` + gerçek `price_date`)
- [ ] `TcmbFxProvider` (USD/TRY, EUR/TRY tarihsel kur + Yahoo `TRY=X` yedek)
- [ ] `YahooFinanceProvider` (BIST `.IS`, ABD Hisse, ETF, Ons Altın `GC=F` / `XAUUSD`) + Gram Altın türetme (`Decimal`)
- [ ] `CashPriceProvider` (`1.0` + döviz nakitte ay sonu kur çevrimi)
- [ ] Redis önbellek katmanı (rate-limit koruması, 10–15 dk TTL)

**Zorunlu Test Kapısı (Adım 3A):**
- [ ] **Birim / Mock HTTP (`pytest` + `respx`):**
  - Hafta sonu/resmi tatil `target_date` (ör. Pazar) için önceki Cuma kapanışını (`price_date`) doğru seçme.
  - TCMB birincil hata verdiğinde Yahoo `TRY=X` yedeğine otomatik geçiş.
  - Gram altın formülünün `(XAU_USD × USD_TRY) / 31.1034768` kesin `Decimal` doğrulaması.
  - Redis önbellek isabetinde (cache hit) dış HTTP çağrısı yapılmadığı testi.
- [ ] **Canlı Duman (`pytest -m live`):** `THYAO.IS`, `AAPL`, `VOO`, `USD/TRY`, `Gram Altın` için geçmiş ay sonu verisi çekimi.
- [ ] **Regresyon:** `scripts/test-all.ps1` tamamen yeşil.

---

### Adım 3B — TEFAS Yatırım Fonları ve Kripto (Binance / CoinGecko)
- [ ] `TefasProvider` (TEFAS resmi API tarihsel kapanış fiyatı)
- [ ] `BinanceCryptoProvider` (birincil `1d` UTC 23:59 kapanış) + `CoinGeckoProvider` (yedek)
- [ ] Paralel fiyat çekimi (`asyncio.gather`) ile önizleme hızlandırması

**Zorunlu Test Kapısı (Adım 3B):**
- [ ] **Birim / Mock HTTP (`pytest` + `respx`):**
  - TEFAS yanıt ayrıştırma ve tatil günü geri dönüş testi.
  - Binance `1d` kline UTC kapanış ayrıştırma + Binance hata/429 durumunda CoinGecko fallback testi.
  - Çoklu varlık önizlemesinde paralel çekim ve tüm `price_snapshots` kayıtlarının TRY çevrim testi.
- [ ] **Canlı Duman (`pytest -m live`):** Örnek TEFAS fonu ve `BTC`/`ETH` geçmiş ay sonu fiyat doğrulaması.
- [ ] **Regresyon:** `scripts/test-all.ps1` tamamen yeşil.

---

### Adım 3C — Eurobond (Manuel Fiyat Override) ve Hata Toleransı
- [ ] `ManualPriceProvider` (Eurobond varlıkları kapanış önizlemesinde doğrudan manuel fiyat girişi bekler)
- [ ] Herhangi bir otomatik kaynak hata verirse akışın çökmemesi (`MISSING` durumu) ve kullanıcının önizleme ekranında fiyatı elle girebilmesi

**Zorunlu Test Kapısı (Adım 3C):**
- [ ] **API Entegrasyon (`pytest`):**
  - Eurobond + otomatik kaynağı hata veren sembol içeren portföyde `preview` çağrısının çökmeden `MISSING` / `MANUAL_REQUIRED` döndürdüğü.
  - Eksik fiyat varken `close` isteğinin reddedildiği (`400`), manuel fiyat override ile tekrar çağrıldığında `is_manual=true` olarak başarıyla kapandığı.
- [ ] **E2E (`Playwright`):** Eurobond içeren portföyde önizleme → eksik fiyat alanına manuel fiyat gir → yeniden hesapla → onayla ve kapat.
- [ ] **Regresyon:** `scripts/test-all.ps1` tamamen yeşil.

---

## Faz 4 — Dashboard, Grafikler ve Yedekleme

**Durum:** Planlandı  
**Amaç:** Günlük takip ve uzun vadeli finansal görünürlük için özet ekranı, grafikler ve yerel veri güvenliğini tamamlamak.

### Adım 4.1 — Güncel Portföy Özeti ve Grafikler
- [ ] `GET /api/v1/portfolio/current` (Redis önbellekli anlık tahmini portföy değeri, varlık dağılımı, güncel `B_t` ve `U_t`)
- [ ] `frontend` Dashboard: Özet kartları + varlık türü dağılım grafiği (Recharts) + açık pozisyonlar tablosu
- [ ] `frontend` Geçmiş Analiz: Korunan Anapara Tabanı vs Portföy Değeri çizgi grafiği, Aylık Harcama Bütçesi sütun grafiği ve ay detay kırılımı

**Zorunlu Test Kapısı (Adım 4.1):**
- [ ] **API Entegrasyon (`pytest`):** `GET /portfolio/current` ağırlık toplamlarının `%100`, `B_t` ve `U_t` değerlerinin son kapanmış ayla tutarlı olduğu.
- [ ] **Frontend Birim (`Vitest`):** Boş portföy (sıfır veri) ve çok aylı veri durumlarında Dashboard/grafik bileşenlerinin hatasız render edilmesi.
- [ ] **E2E (`Playwright`):** Dashboard özet kartlarının, açık pozisyonların ve geçmiş ay detay çekmecesinin doğru verilerle görüntülendiği.
- [ ] **Regresyon:** `scripts/test-all.ps1` tamamen yeşil.

---

### Adım 4.2 — Yerel Yedekleme Sistemi
- [ ] `GET /api/v1/system/backup` (tüm tabloların taşınabilir JSON dışa aktarımı)
- [ ] `scripts/` altında yerel `pg_dump` yedekleme ve geri yükleme betikleri
- [ ] `frontend` arayüzünde tek tıkla **"Yedek İndir (JSON)"** butonu

**Zorunlu Test Kapısı (Adım 4.2):**
- [ ] **API Entegrasyon (`pytest`):** `GET /api/v1/system/backup` çıktısının şema sürümü + tüm 7 tablodaki kayıt sayılarını ve `Decimal` değerlerini kayıpsız içerdiği.
- [ ] **E2E (`Playwright`):** "Yedek İndir (JSON)" butonuna basıldığında geçerli JSON dosyasının indirildiği.
- [ ] **Regresyon:** `scripts/test-all.ps1` tamamen yeşil.

---

## Faz 5 — Otomatik Enflasyon (TCMB EVDS) ve İleri Özellikler

**Durum:** Beklemede  
**Amaç:** İlk 4 faz canlı kullanıma oturduktan sonra enflasyon girişini otomatikleştirmek.

- [ ] `TcmbEvdsInflationProvider` (resmi aylık TÜİK TÜFE verisi — ücretsiz EVDS API anahtarı ile)
- [ ] `app/workers/` altında Redis + ARQ ile ayın 3–6'sı arası enflasyon kontrolü ve otomatik `DRAFT` taslak hazırlama *(nihai onay ve Eurobond fiyatı kontrolü kullanıcıda kalır)*
- [ ] Eurobond için açık veri kaynağı araştırması ve adaptör iyileştirmesi
- [ ] (İsteğe bağlı) İşlem defteri CSV dışa/içe aktarım ve JSON yedekten geri yükleme (restore) ekranı

**Zorunlu Test Kapısı (Faz 5):**
- [ ] `respx` mock HTTP ile EVDS aylık TÜFE ayrıştırma ve idempotent yazım testleri (`pytest`).
- [ ] ARQ görev fonksiyonunun yeni veri geldiğinde tek seferlik `DRAFT` oluşturması, tekrar çalıştığında çift kayıt üretmemesi testi.
- [ ] JSON restore (yapılırsa) round-trip testi: Yedek al → boş DB'ye yükle → tüm bakiye ve kapanmış değerlemelerin birebir aynı olduğunu doğrula.

---

## Değişiklik ve Karar Günlüğü

| Tarih | Faz / Adım | Değişiklik / Not |
| :--- | :--- | :--- |
| 2026-12-30 | Genel | [yazilim-mimarisi.md](yazilim-mimarisi.md) v2 baz alınarak ilk plan oluşturuldu. |
| 2026-12-30 | Genel | Plan, yatay (katman bazlı) yapıdan **dikey dilimli (her adımda çalışır ve tarayıcıdan test edilebilir)** kademeli yapıya dönüştürüldü. |
| 2026-12-30 | Genel | **4 katmanlı otomatik test stratejisi** (`pytest`, `respx`, `Vitest`, `Playwright`, `scripts/test-all.ps1`) ve her adım için **Zorunlu Test Kapısı (Kalıcılık Şartı)** eklendi. |
