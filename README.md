# Market Turu

Ataşehir'deki sekiz market şubesinde (Şok, BİM, A101, iki Migros, CarrefourSA, Tarım Kredi ve Hakmar) alışveriş listendeki ürünlerin fiyatlarını karşılaştıran tek dosyalık, mobil öncelikli bir sayfa.

- **Yayın adresi:** https://levenyalcin.github.io/market-turu/
- **Veri:** [marketfiyati.org.tr](https://marketfiyati.org.tr) (TÜBİTAK BİLGEM)
- **Kurulum yok:** Tarayıcıda açılır, liste tarayıcıda saklanır.

## Kullanım

1. Listeyi her satıra bir ürün gelecek şekilde yapıştır (`Pınar Süt 1 L` gibi marka + miktar en iyi sonucu verir).
2. **Karşılaştır**'a bas.
3. Sonuçlar market market, ürün ürün ve "tek markette alsam?" olarak gösterilir.
4. Ürün detayında **Seçenekler** listesinden aynı ölçüye uyan daha ucuz ürünü veya yarım yağlı/laktozsuz gibi başka bir türü **Seç** ile değiştir; toplamlar anında güncellenir.
5. Adet için satırı `2 x süt 1 l` (veya `2 adet süt 1 l`, `süt 1 l x2`) yaz ya da ürün detayındaki **− / +** düğmelerini kullan. Tüm toplamlar, market grupları ve tasarruf adetle çarpılarak hesaplanır.

iPhone'da Safari → **Paylaş → Ana Ekrana Ekle** ile uygulama gibi kullanılabilir.

## Notlar

- Fiyatlar günlük güncellenir; raf fiyatı farklı olabilir.
- TÜBİTAK verisi şube bazında eksik olabilir; bazı ürünler tek markette görünebilir.
- Mesafeler, izin verirsen bulunduğun konuma göre hesaplanır; izin yoksa yaklaşık gösterilir.
- "Aynı üründe şube farkı" kutusu, seçili her ürünün aynı ürün olarak şubeler arasındaki en pahalı fiyatına göre toplam tasarrufu ve bu tutarın hangi ürünlerden geldiğini gösterir; farklı marka veya tür (organik, gezen tavuk, laktozsuz vb.) bu karşılaştırmaya dahil edilmez. "Fark" sütunu ise tek şubede alırsan aynı ürünler için ne kadar fazla ödeyeceğini gösterir.
- **Ürün ara:** Listeye eklemek için arama kutusuna yaz; API'nin döndürdüğü tüm sonuçlar (100'e kadar) birim fiyatına göre sıralanır, birim fiyat (₺/Lt, ₺/Kg vb.) de gösterilir; tıklayıp listeye ekle.
- **Tür ayrımı:** API "tereyağı" aramasında margarini de döndürüyor (aynı reyon, "Tereyağı Lezzeti" gibi ürün adları). Arama "tereyağı" içeriyorsa margarin ürünleri, "margarin" içeriyorsa tereyağı ürünleri gizlenir; başlıkta kaç ürünün gizlendiği yazar.
- **Diğer şubeler:** Ürün detayında fiyatı olmayan şubeler "Diğer şubelerde fiyat yok: …" olarak gösterilir.
- Sayfa yalnızca kişisel kullanım için, sunucu tarafı yoktur.

## Yerelde çalıştırma

`index.html` tek başına yeterlidir; çift tıklayıp açabilirsin.

## Kaynak

Fiyat verisi `api.marketfiyati.org.tr` üzerinden doğrudan tarayıcıdan çekilir.
