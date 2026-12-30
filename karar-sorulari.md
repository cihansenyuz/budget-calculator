# Bütçe Hesaplayıcı — Cevaplanması Gereken Sorular ve Potansiyel Cevaplar

Bu belge, yazılım mimarisini ve kod tabanını kesinleştirmeden önce netleştirilmesi gereken iş kurallarını, ürün kapsamını ve teknik kararları içerir. Her soru için potansiyel seçenekler ve önerilen yaklaşım listelenmiştir; tercih ettiğiniz seçenekleri `[x]` şeklinde işaretleyebilirsiniz.

---

## 1. Finansal Hesaplama ve İş Kuralları (Domain)

### 1.1. Zarar Sonrası Devreden Eşik Nasıl Çalışmalı?
Bir ay reel zarar edilirse (ör. -%10), bir sonraki ay +%5 reel getiri elde edildiğinde harcama bütçesi oluşmalı mı, yoksa önceki zarar kapanana kadar harcama sıfır mı kalmalı?

- [X] **Seçenek A (Önerilen) — High-Water Mark (Korunan Anapara Tabanı):** Korunan anapara tabanı her ay enflasyon oranında büyütülmeye devam eder. Portföy değeri bu tabanı geçene kadar harcama ve yatırım payı `0` kalır. Uzun vadede satın alma gücünün erimesini engeller.
- [ ] **Seçenek B — Aylık Sıfırlama:** Her ay bağımsız değerlendirilir; bir önceki ayın kapanış değeri yeni ayın başlangıç değeri olur. Zararlı bir aydan sonra gelen pozitif ayda hemen harcama çıkar.
- [ ] **Seçenek C — Kullanıcı Tercihi:** Varsayılan olarak High-Water Mark kullanılır, ancak kullanıcı ayarlarından aylık sıfırlama moduna geçilebilir.

---

### 1.2. Enflasyon Verisi Hangi Kaynaktan Alınacak?
Hesaplamayı tetikleyen aylık enflasyon oranı hangi otoriteden veya yöntemden beslenecek?

- [ ] **Seçenek A (Önerilen) — Resmi TÜİK TÜFE (TCMB EVDS API):** Her ayın 3'ünde (hafta sonuysa ilk iş günü) yayınlanan resmi aylık TÜFE verisi otomatik çekilir.
- [ ] **Seçenek B — Çoklu Kaynak + Manuel Giriş:** Kullanıcı TÜİK, İTO Geçinme İndeksi veya kendi belirlediği özel bir aylık enflasyon oranını seçebilir.
- [X] **Seçenek C — İlk Aşamada Manuel Giriş (Hızlı MVP):** Kullanıcı aylık oranı kendi girer ve hesaplamayı tetikler; otomatik API entegrasyonu 2. faza bırakılır.

---

### 1.3. Ay İçi Para Ekleme ve Çekme (Nakit Akışı) Nasıl Hesaplanacak?
Kullanıcı ay ortasında maaşından yeni menkul kıymet alırsa veya acil nakit çekerse bu hareketler "getiri/zarar" olarak görünmemelidir.

- [X] **Seçenek A (Önerilen) — Gün Ağırlıklı Düzeltme (Modified Dietz):** Ay içinde eklenen/çekilen nakit, ayın kalan gün sayısı oranında enflasyona tabi tutulur. Hem adil hem finansal açıdan standarttır.
- [ ] **Seçenek B — Basit Net Nakit Akışı:** Ay içi tüm giriş/çıkışlar dönem başı değerine doğrudan eklenir/çıkarılır; gün ağırlığı hesaba katılmaz.
- [ ] **Seçenek C — Dönem Sınırında İşlem Kuralı:** Uygulama yalnızca ay başlarında portföy güncellemesi yapıldığını varsayar (en basit ama gerçek hayatta kısıtlayıcı).

---

### 1.4. Harcama (%80) ve Yatırım (%20) Payları Portföye Nasıl Yansıyacak?
Reel getiri pozitif çıktığında hesaplanan harcama payı portföyden fiilen çekilecek mi, yoksa yalnızca bilgilendirme amaçlı mı gösterilecek?

- [X] **Seçenek A (Önerilen) — Çekim Takibi ile Tam Entegrasyon:** Kullanıcı harcama payını portföyden çektiğinde bunu `HARCAMA_ÇIKIŞI` olarak işaretler; sistem bu tutarı sonraki ayın korunan anapara tabanından düşer. %20'lik yatırım payı ise yeni anapara tabanına eklenir.
- [ ] **Seçenek B — Sadece Bütçe Önerisi:** Sistem yalnızca o ay için harcama ve yatırım tutarlarını raporlar; kullanıcının parayı nereden harcadığını takip etmez.
- [ ] **Seçenek C — Özelleştirilebilir Dağıtım Oranları:** Varsayılan `%80 / %20` olarak gelir, ancak kullanıcı bu oranı (ör. `%70 / %30`) profil ayarlarından değiştirebilir.

---

### 1.5. Temettü, Faiz ve Kupon Gelirleri Nasıl Ele Alınacak?
Temettü ödeyen bir hissenin fiyatı ödeme günü düşer. Nakit akışı hesaba katılmazsa getiri eksik ölçülür.

- [X] **Seçenek A (Önerilen) — Manuel Nakit Gelir Kaydı:** Kullanıcı aldığı temettü/faiz/kuponu `TEMETTÜ` / `FAİZ` işlemi olarak kaydeder; nakit bakiye olarak toplam portföy değerine dahil edilir.
- [ ] **Seçenek B — Otomatik Temettü Takibi:** Veri sağlayıcılardan temettü takvimi çekilerek kullanıcının elindeki adede göre otomatik hesaplanır (ek entegrasyon maliyeti vardır).
- [ ] **Seçenek C — MVP'de Kapsam Dışı:** İlk sürümde yalnızca varlık fiyat değişimleri dikkate alınır.

---

### 1.6. İlk Kullanım (Kayıt Olunan İlk Ay) Nasıl Hesaplanacak?
Kullanıcı portföyünü örneğin ayın 18'inde sisteme girdiğinde ilk aylık enflasyon verisi nasıl uygulanacak?

- [X] **Seçenek A (Önerilen) — İlk Tam Ay Kuralı / Kıst (Pro-rata) Enflasyon:** İlk ay için sistemdeki gün sayısı kadar oransal enflasyon uygulanır veya ilk tam ayın kapanışı beklenir.
- [ ] **Seçenek B — Tam Aylık Enflasyon:** İlk giriş tarihi ne olursa olsun yayınlanan tam aylık enflasyon oranı uygulanır.

---

## 2. Menkul Kıymetler ve Piyasa Verileri

### 2.1. İlk Aşamada (MVP) Hangi Varlık Türleri Desteklenecek?
- [ ] **Seçenek A (Önerilen) — Türkiye Odaklı Çekirdek Set:** BIST hisseleri, TEFAS yatırım fonları, Altın (gram/ons), Döviz (USD/EUR), TL Nakit/Mevduat.
- [X] **Seçenek B — Geniş Global Set:** Seçenek A + ABD hisseleri/ETF'leri, Eurobond, Kripto paralar.
- [ ] **Seçenek C — Minimal Başlangıç:** Sadece TEFAS fonları + BIST hisseleri + Döviz/Altın.

---

### 2.2. Fiyat Çekme Zamanı ve Dönem Eşleşmesi Nasıl Olmalı?
Örneğin Mart ayı enflasyonu 3 Nisan'da açıklanır. Portföy değeri hangi günün fiyatıyla ölçülmelidir?

- [X] **Seçenek A (Önerilen — Finansal Tutarlılık) — Ay Sonu Kapanış Fiyatı:** Enflasyonun ait olduğu ayın son iş günü kapanış fiyatları (ör. 31 Mart kapanışı) baz alınır. Böylece enflasyon dönemi ile getiri dönemi birebir örtüşür.
- [ ] **Seçenek B — Yayın Anı Fiyatı:** Enflasyon verisi yayınlandığı andaki (ör. 3 Nisan saat 10:00) güncel piyasa fiyatları çekilir.
- [ ] **Seçenek C — Hibrit:** Varsayılan olarak enflasyon yayın anındaki son geçerli kapanış fiyatı çekilir; tatil günlerinde son işlem günü kapanışı kullanılır.

---

### 2.3. Baz Para Birimi ve Dövizli Varlıklar Nasıl Yönetilecek?
- [X] **Seçenek A (Önerilen) — Tek Baz Para Birimi (TRY):** Tüm yabancı para birimli varlıklar (USD hisse, altın ons vb.) hesaplama anındaki kur ile TRY'ye çevrilir ve TRY enflasyonu uygulanır.
- [ ] **Seçenek B — Çoklu Baz Para Birimi:** Kullanıcı portföyünü USD veya EUR bazlı da tanımlayabilir; bu durumda ilgili bölgenin enflasyon verisi (ABD CPI / Eurozone HICP) kullanılır.

---

## 3. Ürün, Platform ve Kullanıcı Deneyimi

### 3.1. Uygulama Hangi Platformda Çalışacak?
- [ ] **Seçenek A (Önerilen) — Web Uygulaması + PWA:** Hem bilgisayarda hem mobil tarayıcıda uygulama gibi çalışır; tek kod tabanıyla en hızlı geliştirme sürecini sunar.
- [ ] **Seçenek B — Mobil Uygulama (Flutter / React Native):** iOS ve Android için yerel deneyim ve yerleşik push bildirim desteği sunar.
- [X] **Seçenek C — Yerel Masaüstü / Kişisel Araç:** Sadece kullanıcının kendi bilgisayarında çalışan lokal web/masaüstü uygulaması (sunucu maliyeti sıfır).

---

### 3.2. Kullanım Modeli Ne Olacak?
- [X] **Seçenek A — Kişisel Kullanım (Tek Kullanıcı):** Yalnızca sizin kullanacağınız, basit girişli veya kimlik doğrulamasız kişisel araç.
- [ ] **Seçenek B (Önerilen — Ürünleştirme Hedefi Varsa) — Çok Kullanıcılı (Multi-Tenant):** Üyelik, kimlik doğrulama (JWT/OAuth) ve kullanıcı bazlı veri izolasyonu içerir.

---

### 3.3. Portföy Verileri Uygulamaya Nasıl Girilecek?
- [X] **Seçenek A (Önerilen — MVP) — Manuel İşlem/Varlık Girişi:** Kullanıcı menkul kıymet, adet ve işlem tarihini form üzerinden girer.
- [ ] **Seçenek B — CSV / Excel İçe Aktarım:** Aracı kurum veya banka ekstreleri şablon üzerinden toplu yüklenir.
- [ ] **Seçenek C — Otomatik Aracı Kurum / Açık Bankacılık Entegrasyonu:** İleri faz özelliği (lisans, izin ve bakım maliyeti yüksektir).

---

### 3.4. Aylık Hesaplama Tamamlandığında Kullanıcı Nasıl Bilgilendirilecek?
- [ ] **Seçenek A (Önerilen) — Uygulama İçi Özet + E-posta:** Hesaplama bitince e-posta ile aylık bütçe özeti gönderilir ve uygulama içinde bildirim görünür.
- [ ] **Seçenek B — Mobil Push / Telegram Bot:** Anlık bildirim kanalları kullanılır.
- [X] **Seçenek C — Bildirimsiz:** Kullanıcı uygulamayı açtığında güncel dönemin sonucunu görür.

---

## 4. Teknik ve Operasyonel Tercihler

### 4.1. Tercih Edilen Teknoloji Yığını Hangisi?
- [X] **Seçenek A (Önerilen) — Python (FastAPI) + PostgreSQL + Redis + Next.js:** Finansal hesaplamalar (`decimal.Decimal`) ve veri adaptörleri (TEFAS, Yahoo Finance, EVDS) açısından en zengin ekosistem.
- [ ] **Seçenek B — Uçtan Uca TypeScript (NestJS / Next.js + Prisma + BullMQ + PostgreSQL):** Ön yüz ve arka yüz tek dilde yazılır.
- [ ] **Seçenek C — Minimal / Sunucusuz (Next.js + Supabase + Zamanlanmış Fonksiyonlar):** Altyapı yönetimini en aza indirir, küçük ölçekte ücretsiz katmanla çalışabilir.

---

### 4.2. Piyasa Verisi API Bütçesi Nedir?
- [X] **Seçenek A (Önerilen — MVP) — Ücretsiz / Resmi Açık Kaynaklar:** TCMB EVDS (ücretsiz API anahtarı), TEFAS, Yahoo Finance, CoinGecko gibi kaynaklar + önbellek ve yedek (fallback) adaptör katmanı.
- [ ] **Seçenek B — Ücretli Ticari Veri Sağlayıcılar:** Kesintisiz SLA ve lisanslı BIST/global veri akışı (aylık sabit API maliyeti gerektirir).

---

### 4.3. Geçmişe Dönük Düzenleme / Yeniden Hesaplama Desteklenecek mi?
Kullanıcı 2 ay önce unuttuğu bir alım işlemini sonradan eklerse sistem nasıl davranmalı?

- [ ] **Seçenek A (Önerilen) — Versiyonlu Yeniden Hesaplama:** İlgili aydan itibaren sonraki dönemler yeniden hesaplanır, eski hesaplama kaydı denetim izi (audit) için arşivlenir.
- [X] **Seçenek B — Kapanmış Aylar Değiştirilemez (Immutable):** Onaylanmış/kapanmış aylara geçmiş işlem eklenemez; düzeltmeler yalnızca aktif dönemde yapılır.
