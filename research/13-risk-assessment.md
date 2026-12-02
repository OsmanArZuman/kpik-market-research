# Risk analizi

Olasılık ve etki, ilk pilot için nitel uzman değerlendirmesidir. Olasılıklar ölçülmüş oranlar değildir. Eşikler K.PIK için önerilen iç karar kurallarıdır. Platform kuralları ve mevzuat her durumda önceliklidir.

| Risk | Olasılık | Etki | Erken gösterge | Önlem veya durdurma koşulu |
|---|---|---|---|---|
| Yaş, temsil ve vergi kaydı | Yüksek | Kritik | Hesap, banka ve fatura tarafını aynı tüzel/gerçek kişiyle açıklayamama | İlk satıştan önce platforma uygun yetişkin hesap sahibi ve yazılı mali/hukuki yol. Uygun yol yoksa satış açılmaz. |
| Yoğun rekabet | Yüksek | Yüksek | Açık niş farkı yok, çoğu rakip aynı vaadi daha ucuza veriyor | Tasarım, kullanım amacı ve kaliteyle karşılaştır. Genel sloganlı ürünleri başlangıçtan çıkar. |
| Düşük katkı kârı | Yüksek | Kritik | Düşük dolaşımda sabit giderleri karşılamama, bir numune teklifinden sonra marj erimesi | Satış fiyatı, gerçekleşen SKU katkısı, reklam ve iade rezervini sipariş bazında yeniden hesapla. Kötü senaryoda katkı ≤ 0 ise SKU'yu durdur. |
| Kalitesiz baskı | Orta | Yüksek | Referans numunesinde solma, soyulma, renk veya hizalama hatası | Yazılı teknik tolerans ve yıkama testi. İlk desen veya ilk üretici değişiminde yeniden numune. |
| Kargo ve gümrük gecikmesi | Yüksek | Yüksek | Termin tamponu yok, ilk tarama geç, sürpriz masraf | Yerel üretim ve takipli servis. Kesin olmayan rotaya ilan açma. |
| Yüksek iade oranı | Orta | Yüksek | Beden veya beklenenden farklı ürün şikâyeti | Ölçüm tablosu, gerçek fotoğraf, açıklama ve iade rezervi. Sebep kodlarını izle. |
| Hatalı ürün veya yanlış kişiselleştirme | Orta | Yüksek | Yüklenen metin ile üretim PDF'si uyuşmuyor | Karakter sınırı, önizleme, çift kontrol ve kusur için yeniden üretim sözleşmesi. |
| Tasarım kopyalanması | Orta | Orta | Görsel aramada yeni kopyalar, açıklama ve özgün fotoğrafın aynen alınması | Tarihli tasarım dosyası, kaynak ve lisans kaydı, tutarlı bildirim süreci. |
| Marka veya telif ihlali | Orta | Kritik | Sloganda veya görselde hatırlanabilir lisanslı eser ya da marka | Satış bölgesinde marka, tasarım, font ve görseli kontrol et. Hak belirsizse ürünü çıkar. |
| Hesap askısı | Orta | Kritik | Kimlik veya ödeme incelemesi, üretim ortağı/termin ihlali, tekrarlayan IP şikâyeti | Doğru sahiplik ve sevk ülkesi, platform bildirimleri ve uyuşmazlık kayıtları. |
| Döviz ve tahsilat farkı | Yüksek | Yüksek | POD faturası ile pazaryeri tahsilatı farklı kur, para birimi veya günde | Kur şoklarını modelle, satış para birimi ile maliyet uyumunu iyileştir ve kart limitini izle. |
| Tedarikçi bağımlılığı | Orta | Yüksek | Tek varyant/tesis, stok bitince otomatik yanlış ülke | İkinci doğrulanmış atölye veya SKU, sevk ülkesi ve kalite için değişiklik kontrolü. |
| Reklam maliyeti | Yüksek | Yüksek | Müşteri edinme maliyeti reklam öncesi katkıyı aşıyor | Ürün düzeyinde zarar tavanı ve CAC sınırı. Stop kuralı ilk harcamadan önce belirlenir. |
| Düşük organik görünürlük | Yüksek | Orta | Gösterim oluşmuyor veya tıklama zayıf | Arama niyetine uygun başlık ve fotoğraf; trafiği talep dönüşümünden ayrı izle. |
| Nakit akışı baskısı | Yüksek | Kritik | Tedarikçi hemen ücret çekiyor, ödeme rezervde veya geç yatıyor | Sipariş tavanı, payout gecikmesi ve iade fonu. İki tahsilat döngüsünün giderini karşıla. |
| Yanlış niş seçimi | Orta | Yüksek | Tıklama var, sepete ekleme yok; ilgiyi yalnız indirim yaratıyor | Bir ürün ve iki niş için kontrollü test. İlan görünürlüğünü, teklifi ve talebi ayrı incele. |

## En kritik 10 risk

İlk karar sırası, 1) yasal hesap sahipliği, 2) negatif birim katkı, 3) nakit açığı, 4) fikri mülkiyet ihlali, 5) hesap askısı, 6) teslimat ve gümrük hatası, 7) düşük ürün kalitesi, 8) yüksek iade, 9) reklam maliyeti ve 10) kur farkı. Olası satış sayısını artırmak ilk altı riski tek başına çözmez.

Kanıtların dayanağı [platform kuralları](03-marketplace-comparison.md), [yasal gereklilikler](12-legal-compliance.md), [ürün ve baskı doğrulaması](09-inhouse-production.md), [kargo](10-shipping-logistics.md) ve [finans modeli](11-financial-feasibility.md).
