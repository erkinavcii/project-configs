# project-configs

Birden fazla projenin **statik, uzaktan-güncellenebilir config dosyalarını**
tuttuğu ortak repo. Kaynak kod burada değil — her proje kendi (genelde
private) reposunda yaşıyor, sadece "kendini onaran" mekanizmalarının okuduğu
küçük yapılandırma dosyaları burada, proje adına göre klasörlenmiş.

Neden ayrı repo: kaynak kodu private tutup yalnızca bu dosyaları public
yapabilmek için. Bu repo hiçbir kullanıcı verisi, kimlik bilgisi ya da
telif hakkıyla korunan içerik taşımaz — yalnızca CSS seçici / uç nokta gibi
yapılandırma metinleri.

## Yasal unvan ve adres (2026-12-16)

- **Veri sorumlusu / yasal unvan:** `Ali Erkin Avcı (ARKINTECH)` — vergi levhasındaki
  ad soyad ve ticaret unvanı. Unvanın yazılışı değişirse tüm metinlerde tek komutla
  değiştirilir: `grep -rl "(ARKINTECH)" --include=*.html . | xargs sed -i 's/(ARKINTECH)/(YENİ UNVAN)/g'`
- **Marka:** Arkintech (alan adı arkintech.com.tr).
- **Adres:** sokak adresi yazılmaz; yalnızca **Fethiye / Muğla** (İngilizcede
  *Fethiye / Muğla, Türkiye*), yetkili mahkeme **Fethiye**. TC kimlik ve vergi
  numarası da yazılmaz.

## Klasörler

- `Eksim/selectors.json` — [Eksim](https://github.com/erkinavcii/Eksim)
  (gayriresmî Ekşi Sözlük istemcisi) için CSS seçici + uç nokta + `baseUrl`
  config'i. Uygulama bunu `raw.githubusercontent.com` üzerinden günde bir
  kez kontrol eder; site HTML'i değiştiğinde ya da erişim adresi
  taşındığında tek bir commit ile kurulu uygulamalar düzelir, yeni sürüm
  yayınlamaya gerek kalmaz.

- `Eksim/privacy.html`, `Eksim/terms-of-service.html`, `Eksim/index.html` —
  aynı projenin, Google Play'in yayın öncesi **herkese açık URL'den erişilebilir
  olmasını zorunlu tuttuğu** yasal metinleri. Kaynak kod private repoda olduğu için
  burada. Yalnızca Türkçe; uygulama Türkiye'ye yönelik.
  Play Console'a verilecek gizlilik politikası URL'si:
  `https://erkinavcii.github.io/project-configs/Eksim/privacy.html`

  ⚠️ Metinlerde köşeli parantezli boşluk yok, ama **destek adresi
  `destek@eksim.app` henüz kayıtlı değil** — alan adı alınana ya da başka bir
  adresle değiştirilene kadar posta teslim edilemez döner. Kaynak, güncellenirken
  Eksim reposundaki `docs/` klasörüdür — değişiklik oradan yapılıp buraya
  yeniden kopyalanmalı.

- `FamilyPulse/` — [FamilyPulse](https://github.com/erkinavcii/FamilyPulse)
  (aile güvenlik/konum takibi uygulaması) için Google Play'in **yayın
  öncesi zorunlu tuttuğu, herkese açık URL'den erişilebilir olması gereken**
  yasal metinler — kaynak kod (private repo) içinde barındırılamayacakları
  için buradalar. Play Console'a Store listing / Data Safety alanlarına
  girilecek gizlilik politikası ve hesap silme URL'leri buradan verilecek.
  Türkçe + İngilizce, karşılıklı dil geçiş linkleriyle:
  - `privacy.html` / `privacy-en.html` — Gizlilik ve Veri Kullanımı
  - `terms-of-service.html` / `terms-of-service-en.html` — Kullanım Şartları
  - `delete-account.html` / `delete-account-en.html` — Hesap ve Veri Silme Talebi

  ⚠️ **Taslak.** Her sayfada bir TASLAK bandı ve köşeli parantezli
  ([TARİH], [ANALYTICS SAKLAMA SÜRESİ] vb.) doldurulmamış
  alanlar var; hukuki inceleme yapılmadan gerçek yayın URL'si olarak
  kullanılmamalı.

  **Kaynak burası (2026-12-16'dan beri).** Gizlilik metni, uygulamadaki Google
  Analytics for Firebase'i (6 Aralık'ta eklendi, bkz. FamilyPulse `docs/ANALITIK.md`)
  ve Crashlytics'i anlatıyor; Profil > Veri paylaşımı'ndan ikisi de kapatılabiliyor.
  `[ANALYTICS SAKLAMA SÜRESİ]` alanı, Firebase konsolundaki Analytics saklama
  ayarına göre doldurulmalı. FamilyPulse reposundaki `docs/` yalnızca eski kopya.

- `GymProgressTracker/` — [gym_progress_tracker](https://github.com/erkinavcii/gym_progress_tracker)
  (antrenman ve streak takip uygulaması) için Google Play'in yayın öncesi
  zorunlu tuttuğu yasal metinler; kaynak kod private repoda olduğu için burada.
  Türkçe + İngilizce, karşılıklı dil geçiş linkleriyle:
  - `privacy.html` / `privacy-en.html` — Gizlilik Politikası ve KVKK Aydınlatma Metni
  - `terms-of-service.html` / `terms-of-service-en.html` — Kullanım Şartları
  - `delete-account.html` — Hesap ve Veri Silme (tek dosyada iki dilli)
  - `index.html` — bu klasörün belge listesi

  **Kaynak burası (2026-12-15'ten beri).** Açık rıza, gizlilik ve veri metinleri
  önce burada güncellenir; uygulama reposundaki `docs/site/` yalnızca kopya.
  Gizlilik metni, uygulamadaki sağlık verisi açık rıza akışını (kayıtta ayrı kutu,
  ilk girişte onay penceresi, Profil'den geri çekme) anlatıyor.

  ⚠️ **Taslak.** Her sayfanın başında TASLAK bandı var; `[İLETİŞİM E-POSTASI]` alanı doldurulmadı ve hukuki inceleme
  yapılmadı. Play Console'a girilmeden önce tamamlanmalı. Gizlilik metni,
  uygulamanın kullandığı Firebase Crashlytics çökme raporlarını da anlatıyor
  (2026-12-16). Dosya adlandırması ve "sayfa kendi kendine yeter (ortak
  `style.css` yok)" kuralı uygulama reposundaki kopyada da aynı, böylece
  kopyalama birebir; arada dönüştürme adımı yok.

- `AtamaRadari/` — Atama Radarı (kamu personeli ve akademik kadro ilanlarını
  bölüme/şehre göre bildiren uygulama) için Google Play / App Store'un yayın
  öncesi zorunlu tuttuğu yasal metinler. Kaynak kod private repoda olduğu için
  burada. Türkçe + İngilizce, karşılıklı dil geçiş linkleriyle:
  - `privacy.html` / `privacy-en.html` — Gizlilik Politikası ve KVKK Aydınlatma Metni
  - `terms-of-service.html` / `terms-of-service-en.html` — Kullanım Şartları
  - `delete-data.html` / `delete-data-en.html` — Veri Silme. Uygulamada üyelik
    olmadığı için "hesap silme" yerine bu ad kullanıldı; Play Console'daki
    veri silme URL'si alanına bu sayfa verilir.
  - `index.html` — bu klasörün belge listesi

  ⚠️ **Taslak.** Her sayfanın başında TASLAK bandı var; `[İLETİŞİM E-POSTASI]` alanları doldurulmadı ve hukuki
  inceleme yapılmadı. Metin, uygulamanın planlanan veri akışını anlatır
  (rastgele cihaz kimliği + bildirim jetonu + eşleştirme tercihleri sunucuda,
  hassas tercihler yalnızca cihazda, AdMob + UMP izni, Cloudflare'de IP'siz
  tıklama sayımı). Uygulama farklı veri toplarsa metin de güncellenmeli.
  Bu metinlerin tek kaynağı bu klasördür; AtamaRadari reposunda kopyası yok.

- `SalatStreak/` — [Salat_streak](https://github.com/erkinavcii/Salat_streak)
  (namaz takip ve seri uygulaması, geliştirici: **Arkintech**) için Google Play /
  App Store'un yayın öncesi zorunlu tuttuğu yasal metinler. Türkçe + İngilizce:
  - `privacy.html` / `privacy-en.html` — Gizlilik Politikası ve KVKK Aydınlatma Metni.
    Uygulamanın istediği tüm izinler (konum, bildirim, tam zamanlı alarm, açılışta
    başlatma, hareket/pusula, reklam kimliği, Google Play ödeme) ve neden
    istendikleri tablo hâlinde burada.
  - `consent.html` / `consent-en.html` — Açık Rıza Metni: İbadet Kayıtları. Uygulamadaki
    ayrı onay kutusu buraya bağlanır (2026-12-27). Metin esaslı değişirse sayfadaki
    "Metin sürümü" ile uygulamadaki `WorshipConsent.version` birlikte artırılır; uygulama
    o zaman herkese yeniden sorar.
  - `terms-of-service.html` / `terms-of-service-en.html` — Kullanım Şartları
    (vakit hesabı / kıble uyarısı, sosyal özellik kuralları; ücretlendirmede
    paketler, otomatik yenilenen Pro aboneliği ve ödüllü reklam)
  - `delete-account.html` — Hesap ve Veri Silme (tek dosyada iki dilli)
  - `index.html` — bu klasörün belge listesi

  Uygulama içinden açılan adresler:
  `https://erkinavcii.github.io/project-configs/SalatStreak/privacy.html`,
  `.../consent.html`, `.../terms-of-service.html`, `.../delete-account.html` (Türkçe dışındaki
  dillerde `-en` sürümleri).

  ⚠️ **Taslak.** `[İLETİŞİM E-POSTASI]`
  ve `[FIRESTORE BÖLGESİ]` alanları doldurulmadı, hukuki inceleme yapılmadı.
  Metin şu veri akışını anlatır: ibadet kayıtları ve özel profil yalnızca sahibine
  açık, diğer kullanıcılar yalnızca `public_profiles` özetini görür, "Yakındakiler"
  isteğe bağlı ve ~1 km'ye yuvarlanmış, analitik yok, Crashlytics var. Mağaza
  özellikleri açık sürümlerde yalnızca kullanıcının seçtiği ödüllü AdMob reklamı
  (AEA/UK/CH'de UMP onayıyla, ibadet verisi reklama gitmez) ve sunucuda mağazayla
  doğrulanan satın almalar var (2026-12-15). Yeni izin veya veri akışı eklenirse
  metin de güncellenmeli.
  Bu metinlerin tek kaynağı bu klasördür; Salat_streak reposunda kopyası yok.

- `Halfsies/` — [halfsies](https://github.com/erkinavcii/halfsies) (iki kişinin
  ayrı cihazlardan sırayla fotoğraf çekip tek kartpostal oluşturduğu web sitesi)
  için açık rıza, gizlilik ve veri metinleri. Türkçe + İngilizce, karşılıklı dil
  geçiş linkleriyle:
  - `privacy.html` / `privacy-en.html` — Gizlilik Politikası ve KVKK Aydınlatma Metni
  - `consent.html` / `consent-en.html` — Açık Rıza Metni (sitede çekimden önceki
    onay kutusu buraya bağlanır)
  - `terms-of-service.html` / `terms-of-service-en.html` — Kullanım Şartları
  - `delete-data.html` / `delete-data-en.html` — Verilerimi Silme
  - `index.html` — bu klasörün belge listesi

  Sitenin bağlandığı adresler:
  `https://erkinavcii.github.io/project-configs/Halfsies/consent.html` ve
  `.../privacy.html` (İngilizce arayüzde `-en` sürümleri).

  Metin şu veri akışını anlatır: kamera görüntüsü tarayıcıda kalır; yalnızca çekilen
  filtreli kareler ve yazılan kısa yazılar Vercel Blob'da özel erişimle 7 gün tutulur,
  linki olan herkes görebilir, süre dolunca otomatik silinir; çerez, reklam ve analiz
  yok. Site farklı veri toplarsa metin de güncellenmeli. Bu metinlerin tek kaynağı bu
  klasördür; halfsies reposunda kopyası yok.

  Metinler depolama bölgesini **Frankfurt, Almanya** diye yazar: Vercel'de Blob
  deposu açılırken bölge `fra1` seçilmeli, sonradan değiştirilemez. Başka bölge
  seçilirse metin de değişmeli.

  ⚠️ **Taslak.** `[İLETİŞİM E-POSTASI]` alanı doldurulmadı, hukuki inceleme yapılmadı.

- `RezervasyonAsistani/` — [Ai-Reservation-Assistant](https://github.com/erkinavcii/Ai-Reservation-Assistant)
  (konaklama tesisleri için WhatsApp ve web yapay zekâ rezervasyon asistanı) için gizlilik ve
  aydınlatma metni. Türkçe + İngilizce, karşılıklı dil geçiş linkleriyle:
  - `privacy.html` / `privacy-en.html` — Gizlilik Politikası ve KVKK Aydınlatma Metni
  - `index.html` — bu klasörün belge listesi

  Asistanın ilk cevabına eklenecek adres (`tesis/property.json` içindeki `privacy_url`):
  `https://erkinavcii.github.io/project-configs/RezervasyonAsistani/privacy.html`

  Metin şu veri akışını anlatır: mesaj metni sunucuda ve DeepSeek'te işlenir; numara yalnızca cevap ve
  geri dönüş için tutulur; konuşma 30, talep 180 gün sonra silinir. Süreler veya sağlayıcı değişirse
  metin de güncellenmeli. Bu metinlerin tek kaynağı bu klasördür.

  ⚠️ **Taslak.** `[VERİ SORUMLUSU]`, `[İLETİŞİM E-POSTASI]`, `[SUNUCU BÖLGESİ]` ve `[AKTARIM DAYANAĞI]`
  alanları doldurulmadı, hukuki inceleme yapılmadı. DeepSeek'e aktarım için dayanak belirlenmeden asistan
  gerçek misafire açılmamalı.

- `DalgaSavunma/` — [TowerDefence](https://github.com/erkinavcii/TowerDefence)
  (Dalga Savunma / Wave Defense, Unity kule savunma oyunu) için Google Play'in
  yayın öncesi zorunlu tuttuğu yasal metinler. Türkçe + İngilizce, karşılıklı dil
  geçiş linkleriyle:
  - `privacy.html` / `privacy-en.html` — Gizlilik Politikası ve KVKK Aydınlatma Metni
  - `terms-of-service.html` / `terms-of-service-en.html` — Kullanım Şartları
  - `index.html` — bu klasörün belge listesi

  Play Console'a verilecek gizlilik politikası URL'si:
  `https://erkinavcii.github.io/project-configs/DalgaSavunma/privacy.html`

  Metin şu veri akışını anlatır: hesap yok, ilerleme yalnızca cihazda (sunucu yok),
  çökme raporu yok; oyuncu ilk açılışta izin verirse Unity Analytics'e oynanış istatistiği
  (izin Duraklat → Stats ile kapanır, kapatınca Unity'den silme istenir; Bölüm 4); Google AdMob reklamları (oyuncunun seçtiği ödüllü
  reklam + tur sonunda seyrek geçiş reklamı, AEA/UK/CH'de UMP onayı, oyundan
  Duraklat → Ad privacy ile değiştirilir); yerel ağda co-op. Uygulama içi satın alma
  eklenirse metin güncellenmeli. Hesap olmadığı için ayrı veri silme sayfası yok
  (silme: oyunu kaldırmak; gizlilik metni Bölüm 9). Bu metinlerin tek kaynağı bu
  klasördür; TowerDefence reposunda kopyası yok.

  ⚠️ **Taslak.** `[İLETİŞİM E-POSTASI]` ve `[ANALYTICS SAKLAMA SÜRESİ]` (Unity panelindeki
  saklama ayarına göre) alanları doldurulmadı, hukuki inceleme yapılmadı.

- `FishermanShop/` — [fishermanshop](https://github.com/erkinavcii/fishermanshop)
  (Fisherman Shop, dikey ekran Unity balıkçı dükkânı oyunu) için gizlilik metni. Türkçe +
  İngilizce, karşılıklı dil geçiş linkleriyle:
  - `privacy.html` / `privacy-en.html` — Gizlilik Politikası ve KVKK Aydınlatma Metni
  - `index.html` — bu klasörün belge listesi

  Play Console'a verilecek gizlilik politikası URL'si:
  `https://erkinavcii.github.io/project-configs/FishermanShop/privacy.html`

  Metin şu veri akışını anlatır: hesap yok, ilerleme yalnızca cihazda, reklam ve satın alma
  henüz yok; oyuncu ilk açılışta izin verirse Unity Analytics'e oynanış istatistiği (menüdeki
  "İstatistik" düğmesiyle kapanır, kapatınca Unity'den silme istenir); Google Play'in uygulama
  içi değerlendirme penceresi. Reklam veya satın alma eklenince metin güncellenmeli.
  Kullanım şartları henüz yok.

  ⚠️ **Taslak.** `[İLETİŞİM E-POSTASI]` ve `[ANALYTICS SAKLAMA SÜRESİ]` alanları doldurulmadı,
  hukuki inceleme yapılmadı.

- `Topla/` — [topla-otomatiklestir-ol](https://github.com/erkinavcii/topla-otomatiklestir-ol)
  (Topla, Otomatikleştir, Öl / Gather, Automate, Die; Unity zombi savunmalı toplama oyunu) için gizlilik metni.
  Türkçe + İngilizce, karşılıklı dil geçiş linkleriyle:
  - `privacy.html` / `privacy-en.html` — Gizlilik Politikası ve KVKK Aydınlatma Metni
  - `index.html` — bu klasörün belge listesi

  Play Console ve App Store Connect'e verilecek gizlilik politikası URL'si:
  `https://erkinavcii.github.io/project-configs/Topla/privacy.html`

  Metin şu veri akışını anlatır (2026-12-21'deki koda göre): hesap ve sunucu yok; koşu, Altın Tohum, kalıcı
  bonuslar, dil seçimi ve değerlendirme zamanı yalnızca cihazda; reklam ağı, uygulama içi ödeme, analitik ve
  çökme raporu yok (oyundaki reklam ve "Reklamları kaldır" ekranları henüz SDK'ya bağlı değil); özel izin ve
  iPhone izleme izni (ATT) yok; Google Play ve Apple'ın değerlendirme pencereleri. AdMob, satın alma, analitik
  veya ATT eklenince metin **önceden** güncellenmeli. Hesap olmadığı için ayrı veri silme sayfası yok (gizlilik
  metni Bölüm 7). Kullanım şartları henüz yok; ücretli ürün eklenince yazılmalı. Bu metinlerin tek kaynağı bu
  klasördür; Topla reposunda kopyası yok.

  ⚠️ **Taslak.** `[İLETİŞİM E-POSTASI]` alanları doldurulmadı, hukuki inceleme yapılmadı.

- `ChessAnalyser/` — [chessanalyser](https://github.com/erkinavcii/chessanalyser) (uygulama adı: Blunderbook)
  (telefonda yerel motorla sınırsız maç analizi yapan satranç uygulaması) için
  Google Play / App Store'un yayın öncesi zorunlu tuttuğu yasal metinler. Türkçe +
  İngilizce, karşılıklı dil geçiş linkleriyle:
  - `privacy.html` / `privacy-en.html` — Gizlilik Politikası ve KVKK Aydınlatma Metni
  - `terms-of-service.html` / `terms-of-service-en.html` — Kullanım Şartları
    (ücretsiz sürüm ve reklamlar, otomatik yenilenen aylık Pro aboneliği, analizin
    tahmin niteliği, Lichess/Chess.com ile bağlantı olmadığı)
  - `index.html` — bu klasörün belge listesi

  Uygulama içinden (Ayarlar ve Pro ekranı) açılan adresler:
  `https://erkinavcii.github.io/project-configs/ChessAnalyser/privacy.html` ve
  `.../terms-of-service.html` (İngilizce arayüzde `-en` sürümleri).

  Metin şu veri akışını anlatır: hesap ve sunucu yok; maçlar, analizler, istatistikler
  ve kullanıcı adları yalnızca cihazda; maç getirme isteği kullanıcının girdiği adla
  doğrudan lichess.org / api.chess.com'a gider; ücretsiz sürümde Google AdMob (Analiz
  düğmesinden sonra iki açılışta bir video, diğerlerinde üstte banner, AEA/UK/CH'de UMP
  onayı) ve analiz ekranları için internet kontrolü (gstatic / captive.apple.com); Pro
  aboneliği Google Play Billing / StoreKit ile, sunucu doğrulaması yok; motor ağ dosyası
  GitHub'dan bir kez indirilir; analitik ve çökme raporu yok. Hesap olmadığı için ayrı
  veri silme sayfası yok (silme: uygulamayı kaldırmak; gizlilik metni Bölüm 8). Uygulama
  farklı veri toplarsa metin de güncellenmeli. Bu metinlerin tek kaynağı bu klasördür;
  chessanalyser reposunda kopyası yok.

  ⚠️ **Taslak.** `[İLETİŞİM E-POSTASI]`
  alanları doldurulmadı, hukuki inceleme yapılmadı (cayma hakkı istisnası ve yurt dışına
  aktarım notları sayfalarda).

- `SprintTracker/` — [Running_Tracker](https://github.com/erkinavcii/Running_Tracker) (uygulama adı:
  Sprint Tracker; 100 m sprint ve uzun koşuları telefon cepteyken ölçen Android uygulaması) için
  Google Play'in yayın öncesi zorunlu tuttuğu yasal metinler. Türkçe + İngilizce, karşılıklı dil
  geçiş linkleriyle:
  - `privacy.html` / `privacy-en.html` — Gizlilik Politikası ve KVKK Aydınlatma Metni
  - `terms-of-service.html` / `terms-of-service-en.html` — Kullanım Şartları (ölçümlerin tahmin
    niteliği, koşu güvenliği, veriler yalnızca telefonda, OpenStreetMap/ODbL)
  - `index.html` — bu klasörün belge listesi

  Play Console'a verilecek gizlilik politikası URL'si:
  `https://erkinavcii.github.io/project-configs/SprintTracker/privacy.html`

  Metin şu veri akışını anlatır (2026-12-16'daki koda göre): hesap ve sunucu yok; koşular,
  GPS rotaları, notlar ve profil (kilo zorunlu; boy, doğum yılı, cinsiyet isteğe bağlı)
  yalnızca cihazda (drift/SQLite); konum yalnızca sprint/koşu sırasında, arka planda ön plan
  servisi ve bildirimle; ivmeölçer yalnızca sprintte bellekte; internete çıkan tek şey
  `tile.openstreetmap.org` harita karoları (IP + karo koordinatı); GPX paylaşımı kullanıcının
  seçtiği uygulamaya; sesli bildirim telefonun TTS motoruyla; reklam, analitik ve çökme raporu
  yok. Hesap olmadığı için ayrı veri silme sayfası yok (gizlilik metni Bölüm 9). Nabız bandı,
  bulut yedek veya reklam eklenirse metin güncellenmeli. Bu metinlerin tek kaynağı bu
  klasördür; Running_Tracker reposunda kopyası yok.

  ⚠️ **Taslak.** `[İLETİŞİM E-POSTASI]` alanları doldurulmadı, hukuki inceleme yapılmadı
  (kilo/boy verisinin sağlık verisi sayılıp sayılmadığı ve yurt dışına aktarım notları sayfalarda).
  Uygulamada 27 Aralık 2026'da release manifestine `INTERNET` izni eklendi ve paket adı
  `com.arkintech.sprinttracker` oldu (Running_Tracker `known_issues.md` #2 ve #3). Metinlerde
  değişecek bir şey yok; `INTERNET` izni gizlilik metninde zaten listeli.

İleride başka projeler eklenirse aynı desen: `<ProjeAdı>/` altında o
projenin okuduğu dosyalar.
