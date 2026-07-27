# Harmonic Patterns Pro — XABCD Scanner (Pine Script v5)

Hisse senedi, endeks, forex ve kripto varlıklar için **uzman seviyesinde**
harmonik formasyon (XABCD) tarama göstergesi. TradingView'da kullanılmak
üzere Pine Script v5 ile yazılmıştır: `HarmonicPatternsPro.pine`.

> Not: Bu gösterge, Scott Carney'nin *Harmonic Trading* metodolojisi ve
> topluluk tarafından geliştirilmiş XABCD tarayıcılarının (bkz. Kaynaklar)
> kamuya açık Fibonacci oran tabloları temel alınarak, sistem bilgi
> birikimi ve güncel dış kaynak araştırmasıyla sıfırdan geliştirilmiştir.
> Paylaşılan orijinal PDF dosyası (`C:\Users\...`) bu oturumdan, yani
> buluttaki izole çalışma ortamından erişilebilir bir konum olmadığı için
> doğrudan okunamadı — dosyayı bu sohbete yükleyip yeniden paylaşırsan
> içeriğindeki özel stratejileri de göstergeye entegre edebilirim.

## Yöntem

1. **Zig-zag motoru**: `ta.pivothigh` / `ta.pivotlow` ile onaylanmış
   dönüş noktalarından, birbirini takip eden tepe/dip şeklinde alternatif
   bir zig-zag dizisi oluşturulur.
2. Dizideki **son 5 nokta** (X-A-B-C-D) arasındaki bacaklar (XA, AB, BC,
   CD, AD, XC) ölçülür.
3. Bu bacak oranları, aşağıdaki klasik harmonik formasyon tablolarıyla
   (kullanıcı toleransı ± uygulanmış olarak) karşılaştırılır.
4. D noktasında bir formasyon eşleşirse: XABCD çizgileri, nokta
   etiketleri, PRZ (Potansiyel Dönüş Bölgesi) kutusu çizilir ve isteğe
   bağlı `alert()` tetiklenir.

## Desteklenen formasyonlar ve oran tabloları

| Formasyon   | AB/XA        | BC/AB        | AD/XA (D-PRZ)   |
|-------------|--------------|--------------|-----------------|
| Gartley     | 0.618        | 0.382–0.886  | 0.786           |
| Bat         | 0.382–0.500  | 0.382–0.886  | 0.886           |
| Butterfly   | 0.786        | 0.382–0.886  | 1.270–1.618     |
| Crab        | 0.382–0.618  | 0.382–0.886  | 1.618           |
| Deep Crab   | 0.886        | 0.382–0.886  | 1.618           |
| Shark       | 0.446–0.618  | 1.130–1.618  | 0.886–1.130     |

| Formasyon   | AB/XA        | XC/XA        | CD/XC   |
|-------------|--------------|--------------|---------|
| Cypher      | 0.382–0.618  | 1.130–1.414  | 0.786   |

| Formasyon   | BC/AB        | CD/BC        |
|-------------|--------------|--------------|
| AB=CD       | 0.618–0.786  | 1.272–1.618  |

Tüm oranlara, **Ratio Tolerance (%)** girdisiyle her iki yönde de esneme
payı (varsayılan %6) uygulanır — gerçek piyasa dalgalanmaları Fibonacci
seviyelerine nadiren tam isabet ettiğinden.

## Girdi parametreleri

- **Pivot Lookback**: Zig-zag'in duyarlılığı (yüksek = daha az/daha
  önemli dönüşler).
- **Ratio Tolerance (%)**: Fibonacci oran penceresinin toleransı.
- **Require above-average volume at D**: Kripto paritelerinde hacim
  teyidi istenirse açılabilir isteğe bağlı filtre.
- **Patterns to Scan**: Her formasyonu ayrı ayrı açıp kapatma.
- **Visuals**: Renkler, PRZ kutusu, oran etiketleri, özet tablo.
- **Alerts**: D noktasında formasyon tamamlandığında `alert()` çağrısı.

## Kullanım

1. TradingView → Pine Editor → `HarmonicPatternsPro.pine` içeriğini
   yapıştırın → **Add to Chart**.
2. Sağ üstteki tablo son tespit edilen formasyonu ve yön/oranlarını
   gösterir.
3. Alarm kurmak için gösterge üzerinden "Add Alert" → Condition olarak
   göstergeyi ve `Harmonic Pattern Completed` koşulunu seçin (veya
   `alert()` tabanlı otomatik mesajları kullanın).

## Kısıtlamalar

- Pivot onayı, `Pivot Lookback` kadar bar sağa bakılarak yapıldığından, D
  noktası oluştuktan bu kadar bar sonra onaylanır (repaint etmeyen ama
  gecikmeli standart bir pivot tarayıcı davranışıdır).
- Formasyon aralıkları birbirine yakın olabildiğinden (örn. Bat/Crab/
  Cypher/Shark'ın AB/XA aralıkları örtüşür), nadiren birden fazla
  formasyon aynı anda eşleşebilir; kod ilk eşleşeni önceliklendirir.
  Bu, tüm tolerans tabanlı XABCD tarayıcılarının paylaştığı bilinen bir
  sınırlamadır.

## Kaynaklar

- [Harmonic Patterns: Gartley, Bat, Butterfly & Crab — TradingSim](https://www.tradingsim.com/blog/harmonic-patterns-in-stock-trading)
- [Harmonic Patterns — StockCharts ChartSchool](https://chartschool.stockcharts.com/table-of-contents/trading-strategies-and-models/trading-strategies/harmonic-patterns)
- [Harmonic XABCD Pattern Detector — TradingView (only_fibonacci)](https://www.tradingview.com/script/EPN9VWys/)
- [Harmonic Patterns — Indicators and Strategies — TradingView](https://www.tradingview.com/scripts/harmonicpatterns/)
- [pinescript-harmonic-detector — GitHub](https://github.com/luckyJeffy/pinescript-harmonic-detector)
