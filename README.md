# Tesis Planlama Optimizasyonu (3D Facility Layout Optimizer)

Kapı üretim tesisi için üç boyutlu, interaktif yerleşim planlama ve verimlilik analiz aracı.
Saf HTML/CSS/JavaScript ile yazıldı (Three.js), herhangi bir build adımı veya framework gerektirmez.

## Özellikler

- **3 hazır görünüm**: Alternatif 1 (mevcut düzen), Layout B (U-tipi önerilen düzen), Serbest Tasarım
- **Serbest Tasarım modu**: Ana üretim hattı, CNC/kesim makineleri, stok alanları ve teknik altyapıyı
  (Torwegge/Homag/ETA, Toz Emme, Merdiven, Kompresör) mouse ile sürükleyip kendi düzeninizi kurabilirsiniz.
  Sadece idari ofis ve giriş/çıkış kapıları sabittir.
- **3D Yerleşim Editörü**: kendi isim, tür ve renginizle sahneye yeni elemanlar (makine, stok alanı,
  ofis, teknik ünite, forklift/taşıma aracı park alanı) ekleyin; eklediğiniz elemanları silebilirsiniz.
- **Bağlantı Kurma Modu**: herhangi iki eleman arasına Malzeme Akışı veya Forklift Rotası bağlantısı
  çizin; forklift rotalarında sahnede rotayı dolaşan bir taşıma aracı animasyonu görürsünüz.
- **Alan & Metrekare Hesaplayıcı**: fabrika genişlik/derinliğini metre cinsinden girin; toplam alan,
  kaplanan alan, boş alan ve doluluk oranı canlı hesaplanır, 3D taban da bu ölçüye göre yeniden çizilir.
- **Simülasyon Ayarları**: Malzeme Akışı, Spagetti Diyagramı (tüm rotaların düz çizgilerle üst üste
  gösterimi) ve İş Güvenliği Sınırları (makine etrafında güvenlik halkası) açma/kapama anahtarları,
  ayrıca akış animasyon hızını ayarlayan kaydırıcı.
- **Eleman Detayları**: herhangi bir elemana tıklayınca adı, türü, boyutu ve taban alanını gösteren panel.
- **Canlı verimlilik skoru**: Malzeme akış mesafesi, geri akış (backtracking) oranı, toz emme verimi ve
  genel düzen skoru; bir makineyi taşıdığınızda o taşımanın skoru ne kadar değiştirdiğini anında görürsünüz.
- **Ölçüm aracı**: Sahne üzerinde iki noktaya tıklayarak gerçek metre cinsinden mesafe ölçün.
- **Maliyet analizi**: Kendi ₺/metre, günlük sefer sayısı ve yıllık çalışma günü verilerinizi girerek
  canlı lojistik maliyet tahmini alın; Alternatif 1'e göre farkı görün.
- **PDF rapor**: Mevcut 3D görünümü ve tüm metrikleri tek tıkla PDF olarak indirin.
- **3D / 2D (üstten) görünüm**, ızgara ve malzeme akış çizgisi görünürlük kontrolleri.

## Yerel çalıştırma

Herhangi bir statik dosya sunucusu yeterlidir, build gerekmez:

```bash
python3 -m http.server 8000
# veya
npx serve .
```

Ardından `http://localhost:8000` adresini açın.

## GitHub'a yükleme

```bash
git init
git add .
git commit -m "İlk sürüm"
git branch -M main
git remote add origin <repo-url>
git push -u origin main
```

## Vercel'de yayınlama

Bu proje tamamen statik olduğu için Vercel'de herhangi bir build ayarı gerekmez:

1. [vercel.com](https://vercel.com) üzerinden GitHub reponuzu import edin.
2. **Framework Preset**: "Other" / "No Framework" seçin.
3. **Build Command**: boş bırakın.
4. **Output Directory**: `.` (kök dizin).
5. Deploy'a basın.

Alternatif olarak Vercel CLI ile:

```bash
npm i -g vercel
vercel
```

## Dosya yapısı

```
.
├── index.html   → Sayfa yapısı ve tüm UI panelleri
├── app.js       → Three.js sahnesi, sürükle-bırak, metrikler, ölçüm ve PDF mantığı
├── style.css    → Görsel tema ve tüm bileşen stilleri
└── README.md
```

## Notlar

- Maliyet analizi paneli, girdiğiniz varsayımlara dayanan bir **tahmindir**; gerçek maliyetleriniz için
  kendi verilerinizi girin.
- Üç.js ve OrbitControls CDN üzerinden (cdnjs / jsdelivr) yüklenir; internet bağlantısı gerektirir.
