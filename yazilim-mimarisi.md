# Bütçe Hesaplayıcı — Gözden Geçirilmiş Yazılım Mimarisi (v2)

Bu belge, [karar-sorulari.md](karar-sorulari.md) belgesinde kesinleştirilen iş kuralları, ürün kapsamı ve teknik tercihlere göre güncellenmiş yazılım mimarisini tanımlar.

---

## 0. Kararlara Göre Mimari Özet (v1 → v2 Değişiklikleri)

Kesinleştirilen kararlar doğrultusunda ilk taslaktaki çok kullanıcılı/bulut odaklı karmaşıklık sadeleştirilmiş; buna karşılık finansal hesaplama kesinliği ve global varlık fiyatlama katmanı derinleştirilmiştir:

* **Sadeleştirilen / Kaldırılan Bileşenler:**
  * **Kimlik Doğrulama & Çok Kullanıcılık (`users`, JWT, RBAC):** Tek kullanıcılı yerel uygulama kararı (3.1-C, 3.2-A) nedeniyle kaldırıldı; uygulama yalnızca `127.0.0.1` üzerinde çalışır.
  * **Bildirim Altyapısı (`notifications`, e-posta/push):** Bildirimsiz kullanım kararı (3.4-C) nedeniyle kaldırıldı.
  * **Geçmiş Dönem Yeniden Hesaplama (`version`, `/recalculate`):** Kapanmış ayların değiştirilemezliği kararı (4.3-B) nedeniyle kaldırıldı; yerine **Dönem Kilidi (Immutability Guard)** ve kilitleme öncesi **Taslak/Önizleme** adımı eklendi.
  * **Faz 1 Arka Plan Olay Kuyruğu & Polling Daemon:** İlk aşamada enflasyonun manuel girilmesi (1.2-C) ve tek kullanıcı modeli nedeniyle Faz 1'de `Inflation Watcher` / dağıtık worker kuyruğu yerine kullanıcı tetiklemeli **İsteğe Bağlı Ay Kapanış Hattı (On-Demand Close Pipeline)** kullanılır. Redis Faz 1'de yalnızca piyasa verisi önbelleği (rate-limit koruması) olarak konumlanır; Faz 2'de otomatik EVDS çekimi geldiğinde görev kuyruğu (ARQ) rolünü üstlenir.
* **Eklenen / Güçlendirilen Bileşenler:**
  * **Geniş Global Varlık Seti & Tarihsel Ay Sonu Fiyatlama (2.1-B, 2.2-A, 4.2-A):** BIST, TEFAS, ABD Hisse/ETF, Eurobond, Altın (gram/ons), Döviz, Kripto ve Nakit/Mevduat için `target_date` (ayın son iş günü) parametreli çoklu sağlayıcı adaptör katmanı + Eurobond vb. ücretsiz API'si güvenilir olmayan varlıklar için **Manuel Fiyat Girişi / Override** desteği eklendi.
  * **Matematiksel Çekirdek Netleştirilmesi (1.1-A, 1.3-A, 1.4-A, 1.5-A, 1.6-A):** High-Water Mark, gün ağırlıklı Modified Dietz, ilk ay kıst (pro-rata) enflasyon ve **Çekilebilir Harcama Bakiyesi (Spendable Budget Pool)** mekanizması çifte düşüm (double-counting) hatasını önleyecek şekilde kesinleştirildi.
  * **Yerel Yedekleme (Backup/Restore):** Yerel PostgreSQL verilerinin kaybolmaması için tek tıkla JSON/SQL yedekleme eklendi.

---

## 1. Mimari Yaklaşım: Yerel Modüler Monolit

Uygulama, kullanıcının kendi bilgisayarında Docker Compose ile tek komutla ayağa kalkan, sınırları net çizilmiş bir **Modüler Monolit** olarak tasarlanır.

* **Neden Modüler Monolit?** Tüm iş modülleri (Portföy/Ledger, Piyasa Verisi, Enflasyon, Değerleme Motoru, Raporlama) tek bir FastAPI sürecinde ancak birbirine net arayüzlerle (port/adapter) bağlı çalışır.
* **İsteğe Bağlı (On-Demand) İş Akışı:** Faz 1'de kullanıcı ay sonu enflasyon oranını girdiğinde ay kapanışı paralel `asyncio` çağrılarıyla saniyeler içinde hesaplanır ve önizlemeye sunulur. Faz 2'de TCMB EVDS otomatik enflasyon izleyici eklendiğinde aynı değerleme servisi arka plan işçisi (ARQ + Redis) tarafından çağrılabilir.

---

## 2. Sistem Bileşen Diyagramı

```mermaid
flowchart TB
    Browser["Tarayıcı (localhost:3000)\nNext.js Masaüstü Web Arayüzü"]

    subgraph LocalHost["Yerel Çalışma Ortamı (Docker Compose — 127.0.0.1)"]
        subgraph API["FastAPI Uygulama Sunucusu (Modüler Monolit)"]
            Ledger["Portföy & İşlem Defteri\n(Ledger + Dönem Kilidi)"]
            CloseOrch["Ay Kapanış Orkestratörü\n(Taslak / Onay Akışı)"]
            MktAgg["Piyasa Verisi Toplayıcı\n(Tarihsel Ay Sonu Adaptörleri)"]
            InfMod["Enflasyon Modülü\n(Faz 1: Manuel | Faz 2: EVDS)"]
            Domain["Saf Hesaplama Motoru\n(HWM + Modified Dietz + 80/20)"]
            Backup["Yedekleme & Raporlama"]
        end

        DB[("PostgreSQL 16\n(İşlemler, Fiyat Anlık Görüntüleri,\nKapanmış Değerlemeler)")]
        Cache[("Redis 7\n(Faz 1: Piyasa Verisi Önbelleği\nFaz 2: ARQ Görev Kuyruğu)")]
    end

    ExtMkt["Ücretsiz Piyasa Kaynakları\n(TEFAS, Yahoo Finance, TCMB,\nBinance / CoinGecko)"]
    ExtInf["Faz 2: TCMB EVDS API\n(TÜİK TÜFE)"]

    Browser --> Ledger
    Browser --> CloseOrch
    Browser --> Backup

    Ledger --> DB
    Backup --> DB
    CloseOrch --> Ledger
    CloseOrch --> InfMod
    CloseOrch --> MktAgg
    CloseOrch --> Domain
    CloseOrch --> DB

    MktAgg --> Cache
    MktAgg --> ExtMkt
    MktAgg --> DB
    InfMod -. "Faz 2" .-> ExtInf
```

---

## 3. Çekirdek Modüller ve Sorumlulukları

### 3.1. Portföy ve İşlem Defteri (Ledger Modülü)
* Varlıklar yalnızca "mevcut bakiye" olarak değil, kronolojik **işlem defteri (`transactions`)** üzerinden izlenir. Belirli bir tarihteki pozisyonlar bu defterden deterministik olarak hesaplanır.
* **İşlem Türleri ve Nakit Akışı Semantiği:**
  * **Dış Nakit Akışları (Modified Dietz $CF_{\text{adj}}$ hesabına girer):**
    * `CASH_IN`: Portföye dışarıdan nakit (TRY/USD/EUR) girişi.
    * `CASH_OUT`: Portföyden harcama bütçesi dışı anapara çıkışı.
    * *Kullanım Kolaylığı:* Kullanıcı doğrudan `BUY` girdiğinde *"Dış kaynaktan alım"* seçeneğini işaretlerse sistem atomik olarak eşleşen bir `CASH_IN` + `BUY` çifti oluşturur (manuel giriş yükünü azaltır).
  * **Portföy İçi Dönüşümler ($CF_{\text{adj}}$ etkisi = `0`):**
    * `BUY` / `SELL`: Portföy içi nakit ile menkul kıymet alım/satımı.
  * **Portföy İçi Gelirler ($CF_{\text{adj}}$ etkisi = `0`, getiriye dahildir):**
    * `DIVIDEND` (Temettü), `INTEREST` (Mevduat/Nakit Faizi), `COUPON` (Eurobond Kuponu). İlgili para birimindeki nakit bakiyesini artırır.
  * **Harcama Bütçesi Çekimi ($CF_{\text{adj}}$ etkisi = `0`):**
    * `SPEND_WITHDRAWAL`: Kapanmış aylardan doğan **Çekilebilir Harcama Bakiyesi (`spendable_budget_balance`)** havuzundan yapılan fiili çekim. Çekilebilir bakiye aşılırsa sistem uyarı vererek aşan kısmın `CASH_OUT` (anapara çıkışı) olarak kaydedilmesini zorunlu kılar.
* **Dönem Kilidi (Immutability Guard):** En son kapanmış (`CLOSED`) dönemin bitiş tarihine (`<= end_of_month(last_closed_period)`) ait herhangi bir işlem ekleme, güncelleme veya silme isteği `409 Conflict` ile reddedilir.

### 3.2. Piyasa Verisi Toplayıcı (Market Data Aggregator)
* **Tarihsel Ay Sonu Kapanış İlkesi (2.2-A):** Her sağlayıcı tek bir arayüzü uygular:
  ```python
  async def get_closing_price(self, symbol: str, target_date: date) -> PriceQuote
  ```
  `target_date`, enflasyonun ait olduğu ayın son takvim günüdür (ör. Mart için `31 Mart`). Borsa tatili veya hafta sonu durumunda `[target_date - 7 gün, target_date]` aralığındaki **en son işlem gününün kapanış fiyatı** çekilir; hem `target_date` hem gerçek kapanış tarihi (`price_date`) kaydedilir.
* **Varlık Türü → Ücretsiz Sağlayıcı Eşleşmesi (2.1-B & 4.2-A):**

| Varlık Türü (`asset_type`) | Birincil Sağlayıcı | Yedek (Fallback) | Takvim / Kur Notu |
| :--- | :--- | :--- | :--- |
| `TEFAS_FUND` | TEFAS Resmi API | Manuel Fiyat | TR iş günü kapanışı (TRY) |
| `BIST_STOCK` | Yahoo Finance (`SYMBOL.IS`) | Manuel Fiyat | TR iş günü kapanışı (TRY) |
| `US_STOCK`, `ETF` | Yahoo Finance (`AAPL`, `VOO`) | Manuel Fiyat | ABD iş günü kapanışı (USD → ay sonu kur) |
| `CRYPTO` | Binance Public Klines (`1d` UTC close) | CoinGecko `/history` → Manuel | 7/24; ayın son günü UTC 23:59 kapanışı (USD → ay sonu kur) |
| `FX` | TCMB XML / EVDS Günlük Kur | Yahoo Finance (`TRY=X`, `EURTRY=X`) | TR iş günü kapanışı |
| `GOLD` | Ons (`GC=F` / `XAUUSD`) + TCMB USD/TRY | Manuel Fiyat | Gram Altın = `(XAU_USD × USD_TRY) / 31.1034768` (`Decimal`) |
| `EUROBOND` | **Manuel Fiyat Girişi (`ManualPriceProvider`)** | İleride adaptör eklenebilir | Ücretsiz API'lerde ISIN bazlı güvenilir kirli/temiz kapanış fiyatı bulunmadığından ay kapanış önizlemesinde kullanıcıdan alınır |
| `CASH` | Sabit `1.0000` (kendi para birimi) | — | Yabancı para nakitler ay sonu TCMB kuru ile TRY'ye çevrilir |

* **Önbellekleme ve Dayanıklılık:**
  * Güncel portföy görünümü (`GET /portfolio/current`) için çekilen anlık/günlük fiyatlar Redis'te kısa TTL (ör. 10–15 dk) ile önbelleklenir; ücretsiz API rate-limit sınırlarına takılma engellenir.
  * Ay kapanışında çekilen tarihsel fiyatlar PostgreSQL `price_snapshots` tablosuna dondurulur.
  * Herhangi bir sembolün fiyatı otomatik çekilemezse kapanış akışı çökmez; ilgili satır `MISSING` olarak işaretlenir ve kullanıcıya önizleme ekranında manuel fiyat girme imkanı sunulur.

### 3.3. Enflasyon Modülü
* `InflationProvider` arayüzü ile soyutlanır:
  * **Faz 1:** `ManualInflationProvider` — Kullanıcı ay kapanış ekranında ilgili `YYYY-MM` dönemi için aylık enflasyon oranını (ör. `%3.16` → `0.0316`) manuel girer.
  * **Faz 2:** `TcmbEvdsInflationProvider` — Her ayın 3–6'sı arasında resmi TÜİK TÜFE verisini çekip taslak değerleme hazırlayabilir.

### 3.4. Reel Getiri ve Bütçe Hesaplama Motoru (Saf Domain Katmanı)
* Veritabanı, HTTP ve sistem saatinden tamamen bağımsız, saf Python fonksiyonlarından oluşur; %100 birim test kapsamı hedeflenir.
* **Hassasiyet Kuralı:** Tüm hesaplamalarda yalnızca `decimal.Decimal` kullanılır (`float` yasaktır). Yuvarlama (`ROUND_HALF_UP`, 2 ondalık) yalnızca nihai bütçe çıktılarında uygulanır.

#### Kesinleştirilmiş Matematiksel Model (Baz Para Birimi: `TRY`)

Dönem $t$ için toplam takvim günü $D$, aylık enflasyon oranı $\pi_t$, önceki dönemden devreden **Korunan Anapara Tabanı** $B_{t-1}$ (ilk ayda $B_0 = 0$) ve önceki dönemden devreden **Çekilebilir Harcama Bakiyesi** $U_{t-1}$ (ilk ayda $U_0 = 0$) olsun:

1. **Çekilebilir Harcama Bakiyesi Güncellemesi (Çifte Düşümü Önleme Kuralı):**
   Dönem içi harcama çekimleri toplamı $W_{\text{harcama}} = \sum \text{SPEND\_WITHDRAWAL}$ ($0 \le W_{\text{harcama}} \le U_{t-1}$) olsun:
   $$U_{\text{kalan}} = U_{t-1} - W_{\text{harcama}}$$
   *Neden bu havuz şarttır?* Önceki ay pozitif reel getiri sonrası $B_{t-1}$ zaten harcama payı **hariç** tutularak belirlenir. Kullanıcı harcama parasını sonraki ay portföyden çektiğinde (`SPEND_WITHDRAWAL`), bu tutarı tekrar $B_{t-1}$'den düşmek **çifte düşüm** hatası üretir. Bunun yerine `SPEND_WITHDRAWAL`, $U$ havuzundan düşülür; henüz çekilmemiş harcama tutarı ($U_{\text{kalan}}$) ise ay sonu portföy değerinden ayrılarak yeni reel getiri olarak tekrar paylaştırılması engellenir.

2. **Gün Ağırlıklı Enflasyon Düzeltmeli Net Nakit Akışı (Modified Dietz + İlk Ay Kıst Kuralı):**
   Dönem içindeki her dış nakit akışı $CF_i$ (`CASH_IN > 0`, `CASH_OUT < 0`, işlem tarihindeki TRY karşılığı) ayın $d_i \in \{1, \dots, D\}$ gününde gerçekleşmiş olsun. Kalan gün ağırlığı:
   $$w_i = \frac{D - d_i + 1}{D}$$
   $$CF_{\text{adj}} = \sum_{i} CF_i \cdot \left(1 + \pi_t \cdot w_i\right)$$
   * **İlk Ay Doğal Uyumu (1.6-A):** İlk kullanımda $B_0 = 0$ olduğundan, kullanıcının ayın 18'inde girdiği ilk anapara (`CASH_IN`) otomatik olarak $w = \frac{D - 18 + 1}{D}$ oranında kıst (pro-rata) enflasyona tabi tutulur; ayın 1'inde girilmişse $w = 1$ (tam ay enflasyonu) uygulanır.

3. **Satın Alma Gücünü Koruyan Hedef Değer (High-Water Mark):**
   $$V_{\text{hedef}} = B_{t-1} \cdot (1 + \pi_t) + CF_{\text{adj}}$$
   *(Negatif nakit çıkışı nedeniyle $V_{\text{hedef}} < 0$ olursa $0$ olarak tabanlanır.)*

4. **Yatırımlık Portföy Değeri ve Reel Net Getiri:**
   Ay sonu kapanış fiyatlarıyla tüm varlıkların TRY toplamı $V_t$ olsun. Çekilmemiş harcama havuzu düşüldükten sonraki yatırıma ait değer:
   $$V_{t,\text{net}} = V_t - U_{\text{kalan}}$$
   $$R_{\text{reel}} = V_{t,\text{net}} - V_{\text{hedef}}$$

5. **Sabit %80 / %20 Bütçe Dağıtımı ve Yeni Dönem Devirleri:**
   * Eğer $R_{\text{reel}} > 0$ ise:
     $$\text{Harcama Bütçesi}_t = \text{round}_2(R_{\text{reel}} \times 0.80)$$
     $$\text{Yatırım Payı}_t = R_{\text{reel}} - \text{Harcama Bütçesi}_t$$
     $$B_t = V_{\text{hedef}} + \text{Yatırım Payı}_t$$
     $$U_t = U_{\text{kalan}} + \text{Harcama Bütçesi}_t$$
     *(Kontrol eşitliği: $B_t + U_t = V_t$ her zaman birebir dengededir.)*
   * Eğer $R_{\text{reel}} \le 0$ ise (High-Water Mark Koruması):
     $$\text{Harcama Bütçesi}_t = 0, \quad \text{Yatırım Payı}_t = 0$$
     $$B_t = V_{\text{hedef}}$$
     $$U_t = U_{\text{kalan}}$$

---

## 4. Veritabanı Şeması (PostgreSQL 16)

Tüm parasal tutarlar `NUMERIC(18, 6)` (TRY çıktıları `NUMERIC(18, 2)`), adetler `NUMERIC(18, 8)` (kripto hassasiyeti için), oranlar `NUMERIC(10, 6)` olarak saklanır.

| Tablo | Sütunlar | Kısıtlar / Notlar |
| :--- | :--- | :--- |
| `app_config` | `id` (`1`), `base_currency` (`TRY`), `spend_ratio` (`0.80`), `reinvest_ratio` (`0.20`), `portfolio_start_date`, `created_at` | Tek satır kısıtı (`CHECK (id = 1)`) |
| `assets` | `id`, `symbol`, `name`, `asset_type` (`BIST_STOCK`, `US_STOCK`, `ETF`, `TEFAS_FUND`, `EUROBOND`, `GOLD`, `FX`, `CRYPTO`, `CASH`), `currency`, `provider`, `provider_symbol`, `is_active`, `created_at` | `UNIQUE(symbol, asset_type)` |
| `transactions` | `id`, `asset_id`, `tx_type` (`BUY`, `SELL`, `CASH_IN`, `CASH_OUT`, `DIVIDEND`, `INTEREST`, `COUPON`, `SPEND_WITHDRAWAL`), `quantity`, `unit_price`, `total_amount`, `currency`, `fx_rate_to_try`, `total_try`, `executed_at` (`DATE`), `linked_tx_id` (nullable), `note`, `created_at` | `INDEX(executed_at)` — Kapanmış dönem tarihleri DB/servis seviyesinde kilitlenir |
| `inflation_records` | `id`, `period` (`YYYY-MM`), `monthly_rate`, `source` (`MANUAL`, `TCMB_EVDS`), `created_at` | `UNIQUE(period)` |
| `price_snapshots` | `id`, `period` (`YYYY-MM`), `asset_id`, `target_date` (`DATE`), `price_date` (`DATE`), `price`, `currency`, `fx_rate_to_try`, `price_in_try`, `source`, `is_manual`, `captured_at` | `UNIQUE(period, asset_id)` — Kapanış anında dondurulur |
| `monthly_valuations` | `id`, `period` (`YYYY-MM`), `status` (`DRAFT`, `CLOSED`), `opening_protected_base`, `opening_spendable_balance`, `spend_withdrawn`, `net_cash_flow_raw`, `net_cash_flow_adj`, `target_value`, `end_portfolio_value`, `effective_end_value`, `inflation_rate`, `nominal_return`, `real_return`, `spend_budget`, `reinvest_budget`, `closing_protected_base`, `closing_spendable_balance`, `is_prorated_first_month`, `closed_at`, `created_at` | `UNIQUE(period)` — `status = 'CLOSED'` olan satırlar değiştirilemez |
| `monthly_valuation_items` | `id`, `valuation_id`, `asset_id`, `quantity`, `price_in_try`, `market_value_try`, `weight_pct` | `UNIQUE(valuation_id, asset_id)` — Her ayın varlık bazlı denetim kırılımı |

---

## 5. Ay Kapanış İş Akışı (İki Aşamalı Güvenli Kapatma)

Kapanmış aylar değiştirilemez (`4.3-B`) olduğu için hatalı bir fiyat veya eksik işlem yüzünden geri dönülmez bozulma yaşanmasını önleyen **Önizleme → Onay** akışı uygulanır:

1. **Dönem Hazırlığı (Taslak Başlatma):**
   * Kullanıcı kapatılacak dönem (bir önceki kapanmış ayı takip eden `YYYY-MM`) için aylık enflasyon oranını girer (`POST /api/v1/valuations/{period}/preview`).
2. **Pozisyon Çıkarma & Ay Sonu Fiyat Çekme:**
   * Sistem o ayın son günündeki (`target_date`) aktif varlık pozisyonlarını işlem defterinden hesaplar.
   * `Market Data Aggregator`, tüm aktif sembollerin ve ilgili döviz kurlarının `target_date` kapanış fiyatlarını `asyncio.gather` ile paralel olarak çeker.
3. **Eksik / Manuel Fiyat Doğrulama (Eurobond vb.):**
   * Otomatik alınamayan veya `ManualPriceProvider` tanımlı varlıklar (ör. Eurobond) kullanıcıya taslak ekranda düzenlenebilir olarak gösterilir; kullanıcı fiyatları girer/onaylar.
4. **Önizleme (Draft Hesaplama):**
   * Saf hesaplama motoru tüm metrikleri hesaplar: `V_hedef`, `V_t`, `R_reel`, `%80 Harcama`, `%20 Yatırım`, `Yeni Korunan Taban` ve `Yeni Çekilebilir Harcama Bakiyesi`.
   * Kullanıcı eksik işlem fark ederse bu aşamada (dönem henüz `DRAFT` iken) deftere işlem ekleyip önizlemeyi yenileyebilir.
5. **Kesinleştirme ve Kilitleme (`CLOSED`):**
   * Kullanıcı **"Dönemi Onayla ve Kapat"** dediğinde tek bir PostgreSQL transaction'ı içinde:
     * `inflation_records`, `price_snapshots`, `monthly_valuations (status='CLOSED')` ve `monthly_valuation_items` kaydedilir.
     * Bu dönem ve öncesindeki tüm tarihler yeni işlem/düzenlemeye kalıcı olarak kapatılır.

---

## 6. REST API Uç Noktaları

| Metod | Yol | Açıklama |
| :--- | :--- | :--- |
| `GET` | `/api/v1/assets` | Tanımlı varlıkları listeleme / arama |
| `POST` | `/api/v1/assets` | Yeni menkul kıymet tanımlama (BIST, ABD, TEFAS, Eurobond, Kripto vb.) |
| `POST` | `/api/v1/transactions` | Yeni işlem ekleme (kapanmış dönem kontrolü ile) |
| `GET` | `/api/v1/transactions` | Tarih / tür / varlık filtreli işlem defteri |
| `DELETE` | `/api/v1/transactions/{id}` | Yalnızca açık (kapanmamış) dönemdeki işlemi silme |
| `GET` | `/api/v1/portfolio/current` | Güncel varlık dağılımı, tahmini TRY değeri ve çekilebilir harcama bakiyesi |
| `POST` | `/api/v1/valuations/{period}/preview` | Enflasyon + (varsa) manuel fiyatlarla ay kapanışı önizlemesi oluşturma |
| `POST` | `/api/v1/valuations/{period}/close` | Taslak dönemi kesinleştirip kalıcı olarak kilitleme |
| `GET` | `/api/v1/valuations` | Tüm kapanmış ayların enflasyon, reel getiri ve 80/20 bütçe geçmişi |
| `GET` | `/api/v1/valuations/{period}` | Belirli bir ayın varlık bazlı detaylı kırılımı (`monthly_valuation_items`) |
| `GET` | `/api/v1/system/backup` | Tüm veritabanı kayıtlarının taşınabilir JSON yedeğini indirme |

---

## 7. Finansal Doğruluk, Güvenlik ve Yerel Operasyon İlkeleri

* **Float Yasağı:** Python tarafında `Decimal`, veritabanında `NUMERIC` zorunludur; API JSON serileştirmesinde parasal alanlar `string` olarak aktarılır (JavaScript `number` hassasiyet kaybını önlemek için).
* **Değişmezlik ve Denetlenebilirlik:** Kapanmış her ay kendi `price_snapshots` (gerçek `price_date` dahil) ve `monthly_valuation_items` kayıtlarına bağlıdır; sonradan harici API değişse bile geçmiş sonuç asla değişmez.
* **Yerel Güvenlik:** Docker port yönlendirmeleri yalnızca `127.0.0.1:3000` (Frontend) ve `127.0.0.1:8000` (Backend) olarak bağlanır; yerel ağa açık bırakılmaz. PostgreSQL verileri kalıcı Docker volume üzerinde tutulur.
* **Veri Yedekleme:** Tek kullanıcılı yerel kurulumda donanım/Docker arızasına karşı `/api/v1/system/backup` ile düzenli yedek alınması ve `pg_dump` betiği sağlanması mimarinin parçasıdır.
* **Otomatik Test Kapısı (Kalıcılık Şartı):** 4 katmanlı test mimarisi uygulanır — Backend birim ve mock adaptör testleri (`pytest` + `respx`), izole test PostgreSQL üzerinde API entegrasyon testleri (`httpx.AsyncClient`), Frontend bileşen testleri (`Vitest`) ve uçtan uca tarayıcı testleri (`Playwright`). Canlı piyasa kaynakları ayrı etiketli (`pytest -m live`) sözleşme testleriyle doğrulanır. Her geliştirme adımı, kendi zorunlu test kapısından ve `scripts/test-all.ps1` tam regresyon koşumundan geçmeden kalıcı kabul edilmez.

---

## 8. Teknoloji Yığını ve Klasör Yapısı

* **Backend:** Python 3.12 + **FastAPI** + **SQLAlchemy 2.0 (async)** + **Alembic** + **httpx**
* **Veritabanı & Önbellek:** **PostgreSQL 16** + **Redis 7** *(Faz 1: piyasa verisi önbelleği; Faz 2: ARQ otomatik enflasyon görevi)*
* **Frontend:** **Next.js (TypeScript)** + Tailwind CSS + Recharts (yerel masaüstü tarayıcı arayüzü)
* **Çalıştırma:** Docker Compose (`docker compose up -d`) — sıfır sunucu maliyeti

```text
butce-hesaplayici/
├── backend/
│   ├── app/
│   │   ├── api/                 # FastAPI router'ları ve Pydantic şemaları
│   │   ├── domain/              # Saf hesaplama motoru (HWM, Modified Dietz, 80/20, Spendable Pool)
│   │   ├── modules/
│   │   │   ├── ledger/          # Varlıklar, işlem defteri, dönem kilidi
│   │   │   ├── inflation/       # InflationProvider (Faz 1: Manual | Faz 2: TCMB EVDS)
│   │   │   ├── market_data/     # Tarihsel ay sonu adaptörleri (TEFAS, Yahoo, TCMB, Binance/CG, Manual)
│   │   │   ├── valuation/       # Taslak önizleme ve atomik ay kapanış orkestrasyonu
│   │   │   └── system/          # JSON yedekleme / dışa aktarım
│   │   ├── workers/             # (Faz 2) ARQ ile TCMB EVDS enflasyon izleyici
│   │   └── infrastructure/      # PostgreSQL, Redis cache, konfigürasyon
│   ├── alembic/                 # Veritabanı migration dosyaları
│   └── tests/                   # Domain %100 birim testleri & kapanış entegrasyon testleri
├── frontend/                    # Next.js yerel web arayüzü
├── scripts/                     # Yerel pg_dump yedekleme / geri yükleme betikleri
└── docker-compose.yml           # 127.0.0.1'e bağlı tek komutlu yerel kurulum
```

---

## 9. Güncellenmiş Geliştirme Yol Haritası (Dikey Dilimli)

Detaylı görev listesi ve adım bazlı doğrulama kriterleri [gelistirme-plani.md](gelistirme-plani.md) dosyasında takip edilir:

1. **Faz 1 — Çalışan En Basit Çekirdek (Uçtan Uca Manuel MVP):**
   Docker Compose + PostgreSQL + FastAPI + Next.js iskeleti, saf `Decimal` hesaplama motoru (HWM + Modified Dietz + İlk Ay Kıst + 80/20) ve birim testleri; manuel fiyat ve manuel enflasyon girişiyle uçtan uca çalışan en sade arayüz.
2. **Faz 2 — Tam Muhasebe Kuralları ve Güvenli Kapanış:**
   Temettü/faiz/kupon, `SPEND_WITHDRAWAL` çekilebilir bakiye takibi, dış kaynaktan alım kısayolu, iki aşamalı Önizleme → Kilitleme sihirbazı ve kapanmış dönem kilidi (`409 Conflict`).
3. **Faz 3 — Otomatik Ay Sonu Fiyat Adaptörleri (3A → 3B → 3C):**
   Kaynak bazlı kademeli ekleme ve gerçek sembol testleri: (3A) TCMB Kur + Altın + Yahoo Finance (BIST/ABD/ETF) + Redis önbellek, (3B) TEFAS + Binance/CoinGecko Kripto, (3C) Eurobond manuel override ve eksik fiyat toleransı.
4. **Faz 4 — Dashboard, Grafikler ve Yedekleme:**
   Güncel portföy özeti, varlık dağılımı ve geçmiş dönem performans grafikleri (Korunan Taban vs Portföy Değeri, Aylık Harcama Bütçesi), tek tıkla JSON yedekleme ve `pg_dump` betikleri.
5. **Faz 5 — Otomatik Enflasyon ve İleri Özellikler:**
   TCMB EVDS API ile aylık TÜFE otomatik çekimi (ARQ + Redis), Eurobond veri kaynağı iyileştirmesi ve isteğe bağlı CSV/restore.
