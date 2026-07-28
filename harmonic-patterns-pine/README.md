# Harmonic Patterns Pro — Çoklu Ölçek XABCD Tarayıcı + Güven Skoru + Risk Motoru (Pine Script v5)

Hisse senedi, endeks, forex ve kripto varlıklar için **uzman seviyesinde**
harmonik formasyon (XABCD) tarama göstergesi. TradingView'da kullanılmak
üzere Pine Script v5 ile yazılmıştır: `HarmonicPatternsPro.pine`.

Bu gösterge üç kaynaktan sentezlenmiştir:

1. Kullanıcı tarafından paylaşılan **"Eski Vazgeçilmezler, Yeni
   Verimlilikler: Hisse Senetleri ve Kripto Varlıklar İçin Harmonik
   Formasyonların Stratejik Evrimi"** başlıklı araştırma raporu — H.M.
   Gartley'nin 1935 tarihli *Profits in the Stock Market* eserinden Scott
   Carney'nin modern *Harmonic Trading* metodolojisine uzanan tarihsel
   gelişimi, PRZ (Potansiyel Ters Dönüş Bölgesi) kavramını, risk yönetimi
   kurallarını (stop-loss, pozisyon büyüklüğü, risk/reward) ve hisse
   senedi–kripto varlık sınıfı farklarını ele alır.
2. Genel harmonik ticaret literatüründen (bkz. Kaynaklar) ve güncel dış
   kaynak araştırmasından derlenen, kamuya açık Fibonacci oran tabloları.
3. Kullanıcının paylaştığı, çalışan iki referans Pine script'inin
   değerlendirilmesi — bkz. **"Referans script'lerden neler alındı"**.

## Yöntem

1. **Çoklu ölçek zig-zag motoru**: `ta.pivothigh` / `ta.pivotlow` ile
   onaylanmış dönüş noktalarından, birbirini takip eden tepe/dip şeklinde
   alternatif bir zig-zag dizisi oluşturulur (her pivotta o barın RSI
   değeri de saklanır). **İki bağımsız derinlikte** (Kısa Vade ve Uzun
   Vade) eş zamanlı çalışır, böylece aynı grafikte hem küçük hem büyük
   ölçekli harmonik yapılar yakalanır.
2. Dizideki **son 5 nokta** (X-A-B-C-D) arasındaki bacaklar (XA, AB, BC,
   CD, AD, XC) ölçülür.
3. Bu bacak oranları, aşağıdaki klasik harmonik formasyon tablolarıyla
   (kullanıcı toleransı ± uygulanmış olarak) karşılaştırılır — Gartley'nin
   orijinal kesin oranları (örn. Gartley deseninde D = XA'nın tam %78.6'sı)
   Carney'nin PRZ mantığıyla (çoklu Fibonacci ölçüsünün kesiştiği bir
   bölge) birleştirilerek uygulanır.
4. D noktasında bir formasyon eşleşirse:
   - XABCD çizgileri, nokta etiketleri, PRZ kutusu ve isteğe bağlı
     **klasik gölgeli "bowtie" görünüm** (XB/BD/AC iç çizgileri + dolgu)
     çizilir;
   - **B↔D noktaları arasında RSI diverjansı** kontrol edilir (rapor:
     "momentum göstergelerindeki diverjanslar... kritik öneme sahiptir");
   - Formasyon tipi, RSI diverjansı, hacim düşüşü ve trend hizalanması
     ağırlıklandırılarak **0-100 arası bir güven skoru** hesaplanır;
   - **Geçersiz kılma noktasına dayalı stop-loss**, CD bacağının %38.2 ve
     %61.8 seviyelerinden iki take-profit ve hesaplanan **risk/reward**
     oranı üretilir;
   - Hesap büyüklüğü ve risk yüzdesine göre **önerilen pozisyon
     büyüklüğü** hesaplanır (rapordaki "%1/%2 Kuralı");
   - İsteğe bağlı `alert()` tetiklenir (SL/TP1/R:R bilgisiyle birlikte).
5. Sinyal kaydedildikten sonra, fiyatın **TP1'e mi yoksa geçersiz kılma
   stop-loss'una mı önce ulaştığı** otomatik olarak izlenir ve kısa/uzun
   vade için ayrı ayrı bir "geçmiş performans" (kazanma oranı) istatistiği
   biriktirilir.

## Geçmiş performans takibi (win-rate)

Rapor, harmonik ticaretin "sayısal bir oyun" olduğunu ve yüksek başarımlı
bir stratejinin bile işlemlerin bir kısmını kaybedeceğini, dolayısıyla
istatistiksel anlamlılık için çok sayıda işlem üzerinden değerlendirme
gerektiğini vurgular. Bu somutlaştırmak için:

- Her onaylanan sinyal (KV/UV ayrı ayrı) "beklemede" listesine eklenir.
- Sonraki barlarda, o barın en yüksek/en düşük fiyatı TP1'i mi yoksa
  stop-loss'u mu önce test ediyor diye kontrol edilir; TP1 önce
  gelirse **kazanç**, stop-loss önce (veya aynı barda ikisi de tetiklenip
  belirsizse, temkinli varsayımla stop-loss) gelirse **kayıp** sayılır.
- 500 bar boyunca ne SL ne TP1'e ulaşmayan sinyaller, istatistiği
  çarpıtmamak için sonuçsuz sayılıp listeden düşürülür.
- Tablodaki "Geçmiş Performans" satırı, birikmiş kazanma oranını ve
  örneklem büyüklüğünü (`n=`) gösterir — bu, gösterge sadece o barlarda
  zaten bilinen geçmiş fiyat hareketini kullandığından **repaint etmeyen**
  bir istatistiktir.

## Desteklenen formasyonlar ve oran tabloları

| Formasyon   | AB/XA        | BC/AB        | AD/XA (D-PRZ)   |
|-------------|--------------|--------------|-----------------|
| Gartley     | 0.618        | 0.382–0.886  | 0.786           |
| Bat         | 0.382–0.500  | 0.382–0.886  | 0.886           |
| Butterfly   | 0.786        | 0.382–0.886  | 1.270–1.618     |
| Crab (Karınca) | 0.382–0.618 | 0.382–0.886 | 1.618           |
| Deep Crab   | 0.886        | 0.382–0.886  | 1.618           |
| Shark (Şakal) | 0.446–0.618 | 1.130–1.618 | 0.886–1.130     |

| Formasyon   | AB/XA        | XC/XA        | CD/XC   |
|-------------|--------------|--------------|---------|
| Cypher      | 0.382–0.618  | 1.130–1.414  | 0.786   |

| Formasyon   | BC/AB        | CD/BC        |
|-------------|--------------|--------------|
| AB=CD       | 0.618–0.786  | 1.272–1.618  |

Tüm oranlara, **Ratio Tolerance (%)** girdisiyle her iki yönde de esneme
payı (varsayılan %6) uygulanır — gerçek piyasa dalgalanmaları Fibonacci
seviyelerine nadiren tam isabet ettiğinden.

> **Five-O (5-0) deseni hakkında not**: Rapor, Carney'nin keşfettiği diğer
> desenler arasında Bat, Karınca (Crab), Şakal (Shark) ve **5-0**'ı sayar.
> İlk üçü yukarıdaki tabloda uygulanmıştır. 5-0 deseni, klasik XABCD
> yapısından farklı olarak ek bir "0" referans noktası ve D'nin BC
> bacağının tam %50'si olarak tanımlandığı ayrı bir geometriye sahiptir;
> kamuya açık kaynaklarda bu desenin tam oran seti tutarsız şekilde
> aktarıldığından (kaynaklar arasında çelişkili tanımlar mevcuttur),
> yanlış-pozitif üretme riskini almamak için bu sürüme **dahil
> edilmemiştir**. Güvenilir bir kaynak/örnek sağlanırsa eklenebilir.

## Çoklu ölçek tarama (Kısa Vade / Uzun Vade)

Gösterge, aynı anda **iki bağımsız pivot derinliğinde** tarama yapar:

- **Kısa Vade (KV)**: varsayılan pivot uzunluğu 5 — daha sık, daha küçük
  formasyonlar.
- **Uzun Vade (UV)**: varsayılan pivot uzunluğu 13 — daha nadir ama daha
  anlamlı, büyük ölçekli formasyonlar. `Uzun Vade Taramayı da Etkinleştir`
  ile kapatılabilir.

Her iki derinlik de birbirinden bağımsız çizim yapar (etiketler `[KV]` /
`[UV]` ön ekiyle işaretlenir) ve bilgi tablosunda ayrı satırlarda
gösterilir — böylece kısa vadeli gürültü ile uzun vadeli yapı aynı anda
karşılaştırılabilir.

## Güven skoru (0-100)

Her tespit edilen formasyona, katı bir geçti/kaldı sonucu yerine
derecelendirilmiş bir kalite skoru atanır:

- **Taban güvenilirlik**: formasyon tipine göre (Cypher 80, Shark 77,
  Crab 75, Deep Crab 73, Gartley 70, Bat 65, Butterfly 62, AB=CD 55) —
  literatürde daha sıkı geometrik kısıtlara sahip formasyonlara (Cypher,
  Shark, Crab) daha yüksek taban puanı verilir.
- **+10** RSI diverjansı teyit edilirse.
- **+10** hacim düşüşü teyidi açık ve sağlanıyorsa.
- **+10** fiyat, formasyon yönüyle uyumlu tarafta EMA'ya göre konumlanıyorsa.
- Skor 100 ile sınırlandırılır. `Sadece Güçlü Sinyalleri Göster` açılırsa,
  skor `Minimum Güven Skoru`nun altındaki formasyonlar çizilmez/alarm
  vermez.

## Konfirmasyon filtreleri (rapor: "formasyonlar tek başına yeterli değildir")

- **RSI Divergence (B vs D)**: Bullish yapılarda D, B'den daha düşük bir
  fiyat dibi yaparken RSI daha yüksek bir dip yapıyorsa (klasik bullish
  diverjans) teyit sayılır; bearish yapılarda tam tersi kontrol edilir.
- **Require Declining Volume into D**: Rapor, formasyon tamamlanırken
  hacmin düşmesinin (hacim artışından ziyade) daha güvenilir bir tükeniş
  sinyali olduğunu belirtir; açıldığında D barının hacmi, hacim
  ortalamasının altında kalmalıdır.
- **Warn if Timeframe < 4H**: Rapor, kripto piyasalarında 5–15 dakikalık
  zaman dilimlerindeki rastgele gürültüden kaçınmak için 4 saat ve üzeri
  zaman dilimlerini önerir; grafik bundan düşükse tablo bir uyarı gösterir.

## Risk yönetimi motoru (Carney'nin %1/%2 Kuralı)

- **Invalidation Buffer**: Stop-loss, formasyonun kendisine değil "geçersiz
  kılma noktasına" (X noktasının biraz ötesi) yerleştirilir.
- **Take-Profit 1/2**: CD bacağının D'den itibaren %38.2 ve %61.8
  geri çekilme seviyeleri, klasik harmonik hedefleme yaklaşımıyla.
- **Risk/Reward**: TP1'e göre hesaplanır; **Minimum Acceptable
  Risk/Reward** (varsayılan 1:2) karşılanmazsa tabloda turuncu renkte
  vurgulanır.
- **Position Size**: `(Hesap Büyüklüğü × Risk%) / Stop-Loss Mesafesi`
  formülüyle önerilen pozisyon büyüklüğü.

## Girdi parametreleri

- **Zig-Zag / Çoklu Ölçek Tarama**: Kısa/uzun vade pivot uzunlukları,
  uzun vade taramayı açma/kapatma.
- **Ratio Tolerance (%)**: Fibonacci oran penceresinin toleransı.
- **Konfluans / Güven Skoru**: Skoru hesapla, sadece güçlü sinyalleri
  göster eşiği, trend EMA uzunluğu.
- **Confirmation Filters**: RSI diverjansı, azalan hacim şartı, kripto
  zaman dilimi uyarısı.
- **Risk Management**: Hesap büyüklüğü, işlem başına risk %, minimum R:R,
  geçersiz kılma tamponu.
- **Patterns to Scan**: Her formasyonu ayrı ayrı açıp kapatma.
- **Visuals**: Renkler, klasik gölgeli görünüm, PRZ kutusu, SL/TP
  çizgileri, Türkçe isimler, özet tablo.
- **Alerts**: D noktasında formasyon tamamlandığında `alert()` çağrısı
  (SL/TP1/R:R bilgisiyle).

## Kullanım

1. TradingView → Pine Editor → `HarmonicPatternsPro.pine` içeriğini
   yapıştırın → **Add to Chart**.
2. Sağ üstteki tablo, kısa ve uzun vade için ayrı ayrı: son tespit edilen
   formasyonu, yön/oranlarını, güven skorunu, RSI diverjansını, SL/TP
   seviyelerini, R:R'yi ve önerilen pozisyon büyüklüğünü gösterir.
3. Alarm kurmak için gösterge üzerinden "Add Alert" → Condition olarak
   göstergeyi ve `Harmonik Formasyon Tamamlandı` koşulunu seçin (veya
   `alert()` tabanlı otomatik mesajları kullanın).

## Referans script'lerden neler alındı, neler alınmadı

Kullanıcı, geliştirmeye devam etmek için çalışan iki referans Pine
script'i paylaştı (bir "konfluans skoru" motoru + 4 farklı zig-zag
derinliğinde çalışan klasik bir XABCD tarayıcı). Değerlendirme sonucu:

**Alınanlar:**
- Birden fazla pivot derinliğinde eş zamanlı tarama fikri (bu sürümde 2
  derinliğe — Kısa Vade/Uzun Vade — sadeleştirildi).
- XA-XB ve BC-BD kanatlarının `linefill` ile gölgeli çizilmesi (klasik
  "bowtie" harmonik görünüm).
- Formasyon kalitesini tek bir geçti/kaldı sonucu yerine derecelendirilmiş
  bir skorla ifade etme fikri (konfluans/güven skoru).

**Alınmayanlar (gerekçeli):**
- Referans script'teki oran tabloları, sabit bir tolerans bandını (örn.
  Gartley için 0.618 ± %5 → 0.588–0.648) **ayrıca** genel bir tolerans
  çarpanıyla (±%18) genişletiyordu — bu çifte gevşetme, standart
  Gartley/Carney oranlarından belirgin şekilde sapıyor (örn. Gartley'nin
  D/XA'sını 0.786 yerine 0.786–0.886'ya kadar kabul ediyor) ve yanlış
  pozitif oranını artırma riski taşıyor. Bu sürüm, tek bir kullanıcı
  toleransı ile literatürdeki (Gartley 1935, Carney) orijinal dar oran
  bantlarını korumayı tercih etti.
- Referans script'in "konfluans" motorundaki Cypher tanımı (AB/XA, BC/AB,
  CD/BC, XD/XA'yı standart-dışı hedeflerle kontrol ediyordu) standart
  Cypher geometrisiyle (AB/XA, XC/XA, CD/XC) örtüşmüyordu; bu sürüm
  standart tanımı korudu.
- 5-0 (Five-O) deseni ve 4'lü zig-zag derinliği: karmaşıklık/hata riskini
  kontrollü tutmak için kapsam dışında bırakıldı (5-0 için ayrıca bkz.
  aşağıdaki not).

## Kısıtlamalar

- Pivot onayı, ilgili derinliğin pivot uzunluğu kadar bar sağa bakılarak
  yapıldığından, D noktası oluştuktan bu kadar bar sonra onaylanır
  (repaint etmeyen ama gecikmeli standart bir pivot tarayıcı
  davranışıdır).
- Formasyon aralıkları birbirine yakın olabildiğinden (örn. Bat/Crab/
  Cypher/Shark'ın AB/XA aralıkları örtüşür), nadiren birden fazla formasyon
  aynı anda eşleşebilir; kod ilk eşleşeni önceliklendirir. Bu, tüm tolerans
  tabanlı XABCD tarayıcılarının paylaştığı bilinen bir sınırlamadır.
- Güven skoru, literatürdeki genel formasyon güvenilirliği gözlemlerine
  dayanan sezgisel bir ağırlıklandırmadır; istatistiksel olarak geriye
  dönük test edilmiş bir olasılık değildir.
- Bu gösterge bir sinyal/analiz aracıdır, yatırım tavsiyesi değildir.
  Rapor da vurguladığı gibi harmonik ticaret "sayısal bir oyundur" —
  yüksek başarımlı bir strateji bile işlemlerin bir kısmını kaybeder;
  istatistiksel anlamlılık için çok sayıda işlem üzerinden değerlendirme
  gerekir.

## Kaynaklar

Kullanıcının paylaştığı araştırma raporu ve raporun kendi bibliyografyasından:

- H.M. Gartley, *Profits in the Stock Market* (1935, "222. sayfa" Gartley
  deseni)
- Scott Carney, *Harmonic Trading, Volume One: Profiting from the Natural
  Order of the Financial Markets*
- [Harmonic patterns cheat sheet — City Index](https://www.cityindex.com/en-uk/news-and-analysis/harmonic-patterns/?amp=true)
- [The 2% Rule — CME Group](https://www.cmegroup.com/education/courses/trade-and-risk-management/the-2-percent-rule)
- [Harmonic Patterns in Crypto Trading — Phemex Academy](https://phemex.com/academy/what-are-harmonic-patterns)
- [Harmonic Patterns in Crypto Trading — UEEx](https://blog.ueex.com/harmonic-patterns-in-crypto-trading/)
- [Harmonic Trading Strategies and Patterns Explained — TradersMastermind](https://tradersmastermind.com/harmonic-trading-strategies-and-patterns-explained/)

Bu oturumun kendi dış kaynak araştırmasından:

- [Harmonic Patterns: Gartley, Bat, Butterfly & Crab — TradingSim](https://www.tradingsim.com/blog/harmonic-patterns-in-stock-trading)
- [Harmonic Patterns — StockCharts ChartSchool](https://chartschool.stockcharts.com/table-of-contents/trading-strategies-and-models/trading-strategies/harmonic-patterns)
- [Harmonic XABCD Pattern Detector — TradingView (only_fibonacci)](https://www.tradingview.com/script/EPN9VWys/)
- [Harmonic Patterns — Indicators and Strategies — TradingView](https://www.tradingview.com/scripts/harmonicpatterns/)
- [pinescript-harmonic-detector — GitHub](https://github.com/luckyJeffy/pinescript-harmonic-detector)
