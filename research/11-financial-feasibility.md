# Finansal fizibilite

**Karar.** Ücretsiz kargo ve karma reklam içeren örnek modelde, 40 sipariş/ayda hiçbir pilot hem pozitif aylık sonuç hem de %20 katkı marjı sağlamıyor. Etsy ABD'de kişiselleştirilebilir bez çanta ve Amazon Türkiye'de tişört, fiyat ve teklif doğrulaması için ilk adaylar. Trendyol'da tişört kararı komisyon, hizmet bedeli, kargo ve vade teklifine bağlı. Yurt dışı oversize tişört, baz maliyet ve fiyatla zarar üretiyor. Aşağıdaki rakamlar satış tahmini, fiilî kârlılık veya kesin başlangıç sermayesi yerine senaryo sonuçlarını gösterir.

[Excel modeli](../models/kpik-unit-economics.xlsx) · [Girdi ve doğrulama kaydı](../data/cost-assumptions.csv) · [Kargo ve lojistik](10-shipping-logistics.md) · [Yasal gereklilikler](12-legal-compliance.md)

## Kapsam ve kanıt düzeyi

| Girdi | Modelde ne kullanıldı? | Ticari karar öncesi doğrulama |
| --- | --- | --- |
| Fiyat ve satış | Tek ürünlü her pilotta 12, 40 ve 100 sipariş/ay. ABD Etsy tişört 28,99 USD ve çanta 25,99 USD. Amazon Türkiye ve Trendyol tişört 599 TL. | Aynı hedef müşteri ve teslimat vaadinde rakip fiyatları, sepetteki nihai fiyat ve fiilî dönüşüm. |
| Türkiye maliyeti | Tişört 232 TL, bez çanta 159 TL, oversize 347 TL vergi hariç; boş ürün, baskı, işçilik ve paket ayrı. Gidiş taşıması 90 TL vergi hariç anlaşma hedefi. | Birim, baskı alanı, beden, adet, fatura ve vade bazında seri üretim teklifi. Tek parça perakende örnekleri 300 TL tişört, 239 TL çanta ve 529,90 TL oversize; sözleşmeli maliyet teklifi yok. [Tişört](https://baskitasarla.com/kiyafet-baski), [Bez çanta](https://baskitasarla.com/hediye/kadinlar-gunu), [Oversize](https://baskitasarla.com/urun/oversize-tisort) |
| ABD içi üretim | Standart üyelikli katalog tabanları 11,29 USD Bella+Canvas 3001, 9,67 USD OAD113 çanta, 24,79 USD AS Colour 5080. İlk iki ürün için kargo 4,95 USD tarife kıyası, oversize 5,50 USD varsayımı. Girdi vergisi ve kart farkı eklenir. | Aynı baskıcı, depo, SKU, renk, beden ve posta kodunda birleşik teklif. Eyalet vergisi, sürşarj ve tedarikçi fatura kurgusu. [Tişört](https://printify.com/app/products/), [Bez çanta](https://printify.com/app/brand/94/liberty-bags), [Oversize](https://printify.com/app/products/streetwear), [ABD kargo](https://printify.com/shipping-rates/monster-digital/) |
| Almanya içi üretim | 11,29 / 11,00 / 26,00 USD üretim kıyası. Tişört 3,89 USD, çanta 4,99 USD, oversize 5,99 USD kargo. Girdi vergisinde ihtiyatlı %19 ve geri alım sıfır. | Aynı sağlayıcıdan AB lokasyonlu üretim ve kargo teklifi. Çanta kargosu farklı POD sağlayıcısı kıyası, oversize kargosu varsayım. AB vergi yükümlülüğünü ayrıca hesapla. [Tişört kargo](https://printify.com/shipping-rates/textildruck-europa/), [Çanta kargo kıyası](https://www.printful.com/shipping), [Almanya KDV §12](https://www.gesetze-im-internet.de/ustg_1980/__12.html) |
| Trendyol | Giyim ve çantada %20 komisyon + 12 TL/sipariş hizmet bedeli varsayıldı. | Uygulanabilir kategori ve satıcı grubunda komisyon, bedeller ve ödeme koşulları. [Trendyol Akademi](https://akademi.trendyol.com/) |
| Kur | 2 Aralık 2026 TCMB gösterge alış değerleri USD/TRY 50,7677, EUR/TRY 55,1439. Buna yabancı tedarikçi maliyeti için %2 kart makası varsayımı eklendi. | TCMB XML doğrudan erişimde 403 verdi. Aynı değer iki ikincil aktarımda görüldü. Fiilî tahsilat bankası ve kart ekstresi ile güncellenmeli. [TCMB XML](https://www.tcmb.gov.tr/kurlar/202612/02122026.xml), [Tarihli bülten aktarımı](https://evgtechworks.com/tcmb-doviz-kurlari/2026-12-02/), [İkinci aktarım](https://akgunmusavirlik.com.tr/doviz-kurlari) |
| İade, hata ve edinim | Giyimde %8, çantada %4 tam iade; %2 ayrı yeniden üretim. İade başına oransal platform ücretinin %60'ı kadar kredi; geri gelen ürünün yeniden satış değeri sıfır. Ücretli pay %25, ücretli sipariş CAC 5 USD, 4,50 EUR veya 100 TL. | Gerçek iade nedeni, ürün kurtarma değeri, etiket maliyeti, satıcı kredisi ve reklam atfı. |

Etsy Türkiye ücretleri işlem için %6,5, ödeme için %6,5 + 14 TL, düzenleme için %1,67 ve her otomatik yenilemede 0,20 USD ilan bedelidir. Farklı ilan ve ödeme hesabı para biriminde %2,5 kur ücreti modele girer. Ödeme matrahında alıcı vergisinin de kapsanabildiği hesaba katılır. Etsy ücret KDV'si için %20 indirimsiz nakit stresi kullanıldı. Geçerli kimlik verilmesine bağlı olarak platformun kesintisi değişir, beyan ve indirim mali müşavirle doğrulanmalı. 600 TL altı uygun transferde 42 TL transfer bedeli ayrı aylık varsayımdır ve bazda sıfır transfer kabulü kullanılır. Açılış ücreti hesap açmadan doğrulanamadı ve bir defalık bütçeye gerçek tutarıyla eklenmeli. [Etsy ücret politikası](https://www.etsy.com/legal/fees/), [Etsy Payments](https://www.etsy.com/legal/etsy-payments), [Düzenleme ücreti](https://help.etsy.com/hc/en-us/articles/1500011073202-What-is-a-Regulatory-Operating-Fee), [Ücret KDV'si](https://help.etsy.com/hc/en-gb/articles/360040584433-How-VAT-Is-Collected-on-Seller-Fees), [Ödeme işlem ücreti](https://help.etsy.com/hc/en-us/articles/115015628847-What-are-Payment-Processing-Fees-for-Selling-on-Etsy)

Amazon.com ile Amazon.de için satıcı gönderimli standart Individual plan parametresi sırasıyla 0,99 USD ve 0,99 EUR/adet. Giyim komisyonu 15/20 fiyat eşiklerine göre ABD'de %5 / %10 / %17 ve Almanya'da %5 / %10 / %15. Bez çanta sınıfında %15 ve 0,30 USD/EUR asgari. Ürün kategori seçimine ve hesap uygunluğuna göre güncelle. Professional planda adet ücretini sıfırlayıp aylık ücret gir. Yalnız abonelik kıyasında ABD 41, Almanya 40 adet/ayda Pro ücreti Individual toplamının altına iner. Reklam ve hesap özellikleri plan uygunluğuna bağlı. Model Amazon yabancı satış için %1,5 net kur tahsil gideri varsayımı kullanır; banka, program ve para birimini doğrula. Amazon Türkiye giyimde %15,5, çanta sınıfında %17 komisyon ve 99 TL standart aylık ücret, KDV ayrı. Geçici muafiyetler modele alınmadı. [Amazon ABD](https://sell.amazon.com/pricing), [Amazon Almanya](https://sell.amazon.de/en/preisgestaltung), [Amazon Türkiye](https://satis.amazon.com.tr/ucretlendirme), [Amazon Currency Converter](https://sell.amazon.com/programs/amazon-currency-converter/)

## Birim ekonomi ve başabaş

1. Brüt sipariş = ürün fiyatı + alıcıdan tahsil edilen kargo. İçkin satış KDV'si çıkarılır ve iade olasılığıyla net satış beklenen değere çevrilir. Pazar yerinin brüt fiyat üzerine tahsil ettiği alıcı vergisi satıcı geliri dışında tutulur.
2. Komisyonun ürün ve alıcı kargo tutarlarını kapsayabilmesi nedeniyle platform ücreti brüt matraha bağlıdır. İşlem/komisyon, ödeme, düzenleme, kur, ilan, atfedilen Offsite Ads ve varsa indirilemeyen ücret KDV'si ayrı hesaplanır. İade ücret kredisi düzenlenebilir.
3. Üretim, paketleme, taşıma, gümrük, iade lojistiği, yeniden üretim, indirilemeyen girdi vergileri ve harmanlanmış reklam maliyeti düşülür. Katkı oranı, iade sonrası ve KDV hariç net satış üzerinden ölçülür.
4. Vergi öncesi aylık faaliyet sonucu = sipariş adedi × katkı − aylık sabit gider. Katkı pozitifse başabaş sipariş = aylık sabit gider ÷ birim katkı, yukarı yuvarlanmış. Pozitif olmayan birim katkıda hacim başabaşı oluşmaz.
5. Tevkifat, vergi açısından mahsup potansiyeli olan nakit kesintisi olarak ayrı tutulur. Model kapsama giren Türkiye pazar yeri ödemelerinde %1 uygular. Ürün sınıfına göre satış KDV'si, gider KDV'sinden bağımsız düzenlenir. Kesin yükümlülük şirket ve işlem türüyle değerlendirilir. [GİB tevkifat tebliği](https://gib.gov.tr/mevzuat/kanun/433/teblig/6659), [GİB tevkifat oranı](https://gib.gov.tr/mevzuat/kanun/433/bkk/1232), [GİB KDV oranları](https://cdn.gib.gov.tr/api/gibportal-file/file/getFileResources?objectKey=arsiv%2Fyardim-kaynaklar%2Fyararli-bilgiler%2Fkdv-oranlari.pdf)

### Ücretsiz kargo ve karma reklam ile beklenen senaryo

TRY tutarları yuvarlandı. Her hücre katkı TRY/sipariş gösterir. Tahminin ürün portföyü geneline ait ortalama gibi okunması hatalı olur.

| Kanal ve üretim rotası | Tişört | Bez çanta | Oversize tişört |
| --- | ---: | ---: | ---: |
| Etsy ABD ve ABD içi POD | 23 | 64 | −373 |
| Etsy Almanya ve Almanya içi POD | −151 | −242 | −862 |
| Amazon.com ve ABD içi POD | −110 | −58 | −529 |
| Amazon.de ve Almanya içi POD | −180 | −315 | −865 |
| Amazon.com.tr ve yerel atölye | 52 | −11 | 51 |
| Trendyol ve yerel atölye | 14 | −35 | 6 |
| Etsy ABD ve Türkiye'den gönderim | Teklif gerekli | Teklif gerekli | Teklif gerekli |

Etsy ABD tişörtte yaklaşık 0,46 USD katkı, bez çantada 1,25 USD katkı ve Etsy Almanya tişörtte yaklaşık −2,74 EUR katkı oluşur. Açık katalog maliyetleri, yerel vergiler ve uluslararası sözleşme koşulları bağlayıcı teklif yerine kırılganlığı göstermek için kullanıldı. ABD içi POD ile Türkiye'den ABD'ye gönderimde ilan fiyatları aynıdır. Türkiye rotasında 40 sipariş ve %20 hedef marj için gümrük ve taşımanın vergi dahil sipariş başı üst bütçesi tişört 360 TL, bez çanta 433 TL ve oversize 514 TL. İade taşıma varsayımı bu bütçe hesaplanmadan düşülmüştür. Türkiye'den ABD'ye gönderimde taşıyıcının gidiş ve DDP ek maliyeti girilene kadar üç rotada katkı hücreleri boş kalır. Almanya ve Birleşik Krallık için doğrudan ihracat lojistiği ayrı rota çalışmasında; aynı tutarların kullanımı uygun olmaz. [Kargo senaryoları](10-shipping-logistics.md)

### Hacim ve satış kombinasyonları

| Pilot | 12 sipariş, sonuç TRY | 40 sipariş, sonuç TRY | 100 sipariş, sonuç TRY | Reklamsız 40, sonuç TRY | Ücretli kargo 40, sonuç TRY | Başabaş adet |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Etsy ABD tişört | −3.720 | −3.065 | −1.663 | −527 | 4.217 | 172 |
| Etsy ABD bez çanta | −3.237 | −1.457 | 2.357 | 1.081 | 6.179 | 63 |
| Etsy ABD oversize | −8.482 | −18.940 | −41.350 | −16.402 | −10.198 | Oluşmuyor |
| Amazon TR tişört | −3.476 | −2.021 | 1.096 | −1.021 | −395 | 79 |
| Trendyol tişört | −3.828 | −3.428 | −2.571 | −2.428 | −1.904 | 280 |

Ücretli kargo satırında aynı ürün fiyatı üzerine kargo ekleniyor ve dönüşüm sabit tutuluyor. Örneğin Etsy ABD çanta müşterisi 25,99 + 4,99 = 30,98 USD öder. Katkı 254 TL ve marj %16,9 olur. Karma reklamla 40 siparişte hem sabit gideri hem %20 marjı sağlayan brüt fiyat yaklaşık 32,65 USD; aynı hesap tişörtte 38,11 USD, Amazon Türkiye tişörtte 691,50 TL, Trendyol tişörtte 778,46 TL verir. Bu eşikler ilgili satış ücretleri ve diğer koşullar sabitken hesaplandı. Alıcıların bu bedelleri kabul etmesi, kargo ilavesinin ücret kademesini değiştirip değiştirmemesi ve rekabet test edilmeli.

### Duyarlılık

Aşağıdaki değerler TRY/sipariş katkısıdır. Ortak kur şoku TRY'ye çevrilen hem gelirleri hem yabancı maliyetleri oynatır, ayrı kart kuru şoku yalnız yabancı tedarik ve taşıma maliyetini artırır. İç kargoda yaklaşık 228 TL brüt anlaşmasız stres kullanıldı, Amazon TR oversize satırında yaklaşık 260 TL. Birleşik stres kur −%10, yabancı tedarik maliyet makası +%10, tam iadeler +5 puan, CAC +%50 ve iç kargo şokunu birlikte ele alır.

| Pilot | Baz | Kur −%10 | Kur +%10 | Tedarik kuru +%10 | İade +5 puan | CAC +%50 | Anlaşmasız kargo | Birleşik |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Etsy ABD tişört | 23 | 19 | 27 | −71 | −56 | −8 | 23 | −167 |
| Etsy ABD bez çanta | 64 | 56 | 72 | −20 | −9 | 32 | 64 | −115 |
| Amazon TR tişört | 52 | 52 | 52 | 52 | 23 | 39 | −50 | −91 |
| Trendyol tişört | 14 | 14 | 14 | 14 | −14 | 2 | −88 | −128 |

Etsy Offsite Ads için, atfedilen siparişlerde %15 oranı ve sipariş başına 100 USD tavanı işlendi. %100 atıf stresi Etsy ABD tişört katkısını −229 TL'ye, çantayı −168 TL'ye indirir. Eşik sonrasındaki %12 zorunlu oranı veya fiilî atıf payını ücretler ve pilot girdilerine işle. [Etsy reklam ve ücret politikası](https://www.etsy.com/legal/fees/)

## İlk ay bütçesi ve altı aylık likidite

Modelin bir defalık hazırlık girdisi 11.000 TL. Bunun 6.000 TL'si numune ve ürün çekimi, 5.000 TL'si kuruluş/operasyon hazırlığı. Aylık ortak 4.000 TL sabit gider, 5.000 TL nakit tamponu. Bunlar teklif alınana kadar planlama rakamları. Kurucu ücreti, zorunlu sigorta primi, ek hukuk/vergi danışmanlığı, uluslararası uygunluk maliyeti ve geçerli yabancı KDV kaydı gibi yükümlülükler işletme biçimiyle netleştiğinde giderlere girilmeli. Tasarlabas seçilirse duyurulan 1.000 TL/ay tasarım hizmeti ve bakiye ön yüklemesi için ayrı ödeme zamanı gerekir. [Tasarlabas POD bayiliği](https://tasarlabas.com/pages/pod-basvuru)

| Pilot | İlk ay 12 sipariş nakit tabanı | Altı ay ölçekleme nakit tabanı | Altıncı ay vadesi gelmemiş tahsilat |
| --- | ---: | ---: | ---: |
| Amazon TR tişört | 24.951 TL | 63.570 TL | 12.613 TL |
| Trendyol tişört | 24.832 TL | 76.554 TL | 19.214 TL |
| Etsy ABD bez çanta | 30.826 TL | 109.884 TL | 43.780 TL |
| Etsy ABD tişört | 32.074 TL | 123.248 TL | 46.671 TL |

İlk ay sütununda tüm ilk ay masraflarının tahsilattan önce finanse edildiği varsayılır. Altı ay 12 / 25 / 40 / 40 / 40 / 40 sipariş rampası ve muhafazakâr ay içi nakit dibi kullanılır. Satışlar ay içine eşit dağılır. Platform ödemesi 20–35 gün, rezerv örnek akışları ilave 15–30 gün olarak modellenir. Bankaya düşecek tutar, satış gelirlerinden platform ücretleri, ücret vergisi, iadeler ve tevkifat ayrıldıktan sonra hesaplanır. POD siparişi önceden kart/bakiyeden çekilebilir. Bu nedenle pozitif katkı dahi işletme sermayesi ihtiyacını ortadan kaldırmaz. KDV mahsupları ve pozitif dönem için %25 geçici nakit vergi karşılığı, mali müşavir hesabına açık girdilerdir. Modelin varsayılan ilk ay aralığı yaklaşık **25.000–33.000 TL**. Altı ay değerleri pilotun sipariş hedefleri ve olası zararlarıyla elde edilen finansman testidir. [Printify tahsilat](https://help.printify.com/hc/en-us/articles/4483601124113-How-does-the-payment-process-work), [Etsy ödeme takvimi](https://help.etsy.com/hc/en-us/articles/115015747228-How-to-Manage-Your-Payment-Account), [Etsy rezerv politikası](https://help.etsy.com/hc/en-us/articles/360058722214-What-is-a-Payment-Account-Reserve), [Amazon Türkiye ödeme ve ücretler](https://satis.amazon.com.tr/ucretlendirme)

## Yatırım eşikleri

- Yazılı teklifleri ve hedef fiyatı girdikten sonra beklenen iade ve CAC ile **en az %20 katkı** ve ölçülen talep hızında sabit gider başabaşı aranmalı. Bu oran bir yönetim hedefidir.
- Birim katkı birleşik stres altında negatif kaldığında harcama başlatmadan ürün fiyatı, tedarikçi, kargo veya reklam payı değiştirilmeli. Talep sabit varsayımıyla iyileşen satış senaryosu, fiilî pilotta sepet dönüşümü ve teslim performansıyla sınanmalı.
- 12 siparişlik denemeden önce 6 aylık satış artışına sermaye ayrılması gerekli değildir. Her yeni siparişte ödeme ön finansmanı, gerçekleşen kâr, tahsilat günü ve müşteri iadesi ayrı kaydedilmeli.
- Finansal tablolarda öncelikli üç SKU var. Sweatshirt, hoodie, şapka, poster, kupa, telefon kılıfı ve diğer hediyelikler ürün bölümünde karşılaştırılmıştır. O kategorilerde SKU, sözleşmeli üretim, gerçek teslimat ve iade masrafları eşleştirilmeden finansal sonuç yayımlanmadı. [Ürün analizi](05-product-analysis.md)
