# K.PIK araştırma durumu

**Teslim hedefi** 3 Aralık 2026, 07.00 (Türkiye saati). **Araştırma kesiti** 2 Aralık 2026. Bu dosya, tamamlanan araştırma ve gerçek ticari karardan önce çözülmesi gereken veri boşluklarını birlikte gösterir.

| Faz | Durum | Kaynak kaydı | Çıktılar |
|---|---|---:|---|
| 1. Pazar yerleri ve resmî kurallar | Tamamlandı | 124 | [03 Kanal karşılaştırması](research/03-marketplace-comparison.md), [12 Yasal uygunluk](research/12-legal-compliance.md) |
| 2. Pazar, rakip ve anahtar kelime | Tamamlandı, ölçüm boşlukları var | 83 | [02 Pazar](research/02-market-analysis.md), [04 Rakip](research/04-competitor-analysis.md), [06 Niş](research/06-niche-analysis.md), [07 Anahtar kelime](research/07-keyword-research.md), ilgili iki CSV |
| 3. Ürün, tedarikçi ve üretim | Tamamlandı, teklif ve numune bekleniyor | 74 | [05 Ürün](research/05-product-analysis.md), [08 Tedarikçi](research/08-pod-suppliers.md), [09 Üretim](research/09-inhouse-production.md), ilgili iki CSV |
| 4. Kargo, operasyon ve finans | Tamamlandı, canlı maliyet girdileri açık | 51 | [10 Kargo](research/10-shipping-logistics.md), [11 Finans](research/11-financial-feasibility.md), ilgili iki CSV ve [Excel](models/kpik-unit-economics.xlsx) |
| 5. Risk ve karar | Tamamlandı | Önceki fazların sicili | [01 Yönetici özeti](research/01-executive-summary.md), [13 Risk](research/13-risk-assessment.md), [14 Strateji](research/14-strategic-recommendations.md), [15 Kaynak sicili](research/15-source-register.md), [16 Açık sorular](research/16-open-questions.md), README ve kaynak CSV |

Kaynak sicilinde 332 bulgu kaydı ve 291 benzersiz URL var. Kaynak sayıları bulgu kayıtlarını sayar. Bir URL, farklı kapsam veya ürün doğrulamalarında birden çok kayıtta bulunabilir. Kısmi ve erişim kısıtlı kayıtlar ayrıca işaretlidir. Faz numaraları karar sırasını gösterir. Bağımsız kaynak toplama işleri paralel yürütüldü.

## Faz 1 · Hesap ve mevzuat

**Tamamlanan.** Etsy, Amazon.com, Amazon.com.tr, Amazon.de, Amazon.co.uk ve Trendyol için açık kurallar, yaş ve temsil, banka ve ödeme, üretim ortağı, DDP, tüketici ve vergi yükümlülükleri incelendi.

**Açık.** K.PIK’e uygun satıcı statüsü ve yetişkin mali taraf, Trendyol’a ait kategori komisyonu, termin ve POD kabulü, Amazon Merch Türkiye uygunluğu ve hesaba özel ödeme/rezerv.

**Sonraki iş.** Yazılı şirket ve temsil görüşü ile platformun gerçek satıcı ücret ve koşullarını alma.

## Faz 2 · Talep ve rekabet

**Tamamlanan.** 30 gerçek örnek, üç pazar yeri için 40’ar aday sorgu ve ülke bazında açık pazar göstergeleri işlendi. 10 Etsy mağazası, 10 Trendyol markası ve 10 Amazon ürünü var. Amazon ürünleri 6 ABD ve 4 Birleşik Krallık örneği.

**Açık.** Amazon Türkiye’de yeterli rakip örneği bulunamadı. Bazı Amazon ABD/BK verileri vitrin, indeks veya ikincil ASIN kaydından. Canlı sepet fiyatı, sevk süresi ve bazı mağaza ölçüleri bilinmiyor. Arama hacmi ve sayısal rekabet doğrulanmadı. Google Trends grafik serisi erişilemedi ve otomatik tamamlama gözlenmedi.

**Sonraki iş.** Eşleştirilmiş fiyat ve teslimat kontrolü. İzinli satıcı aracı veya manuel arama arayüzüyle bir pazar, aynı gün ve aynı cihaz/konumda ilk 10 aday sorgunun ölçümü.

## Faz 3 · Ürün ve tedarik

**Tamamlanan.** 10 ürün kategorisi, 9 sağlayıcı, 5 üretim modeli ve 5 baskı tekniği karşılaştırıldı. Ekipman için fire, bakım ve kapasiteyi içeren başabaş örneği hazırlandı.

**Açık.** SKU’ya özel B2B fiyat, atölye kapasitesi, gerçek renk/kalıp ve baskı kalitesi, paketleme, entegrasyon, tedarikçi iade ve tekrar üretim hizmet düzeyi.

**Sonraki iş.** Aynı ürün şartnamesiyle karşılaştırılabilir yazılı teklifler. Ticari onaydan sonra iki sağlayıcıyla numune.

## Faz 4 · Rotalar, birim ekonomi ve nakit

**Tamamlanan.** Altı temel rota, 40 kargo satırı, üç öncelikli ürün için kanal/üretim kombinasyonları, düşük/temel/yüksek satış, ücretli/ücretsiz kargo, reklam ve kur/iade duyarlılığı. Excel 12 sayfa ve 14.654 formülle düzenlenebilir varsayımlar, başabaş ve altı aylık nakit planı içeriyor. LibreOffice ile yeniden hesaplandı. Fiyat değiştirildiğinde katkı ve başabaşın güncellendiği, teklif girildiğinde ilgili rotanın hesaplamaya geçtiği denendi. Yayıma hazır dosyada örnek değişiklikler yerine başlangıç girdileri ve bunların yeniden hesaplanan sonuçları var.

**Açık.** Türkiye’den ABD’ye DDP ve tersine lojistik, gerçek yurtiçi anlaşmalı taşıma, aktif LX kabulü, hedef ülkede üretilecek SKU, fiili banka kuru, vergi ve ödeme vadeleri. PTT yurtiçi resmî PDF erişimi başarısızdı. Şube ücretleri iki ikincil aktarımla kontrol edildi.

**Sonraki iş.** Yetkili operatörden kalemli taşıma ve iade teklifi, ürün sağlayıcısından teyit, gerçek ücret ve tahsilat bilgilerinin modele girilmesi.

## Faz 5 · Karar

**Tamamlanan.** Risk tablosu, karar eşikleri, ilk pilot ve yatırım öncesi karar hazırlandı. Kamuya açık kanıtlar koşullu bir Etsy ABD ve Trendyol Türkiye pilotu için araştırma önceliğini belirliyor. Bugünkü karar, hesap yapısını ve fiyat/marjı doğrulayana kadar satışa başlamayı ertelemek.

**Açık.** Satış, dönüşüm, reklam edinme gideri, iade, kusur ve teslimat performansı gerçek pilot verisi bekliyor.

**Sonraki iş.** [Açık kararları](research/16-open-questions.md) öncelik sırasıyla kapatma. Araştırma süresince hesap açma, sipariş, gerçek ilan, harcama veya ticari sözleşme kabulü gerçekleştirilmedi.
