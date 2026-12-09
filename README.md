# ceparsiv-privacy

CepArşiv Android uygulamasının (`com.seustudios.ceparsiv`) Türkçe gizlilik politikası web sitesi. Geliştirici/yayıncı: SEU Studios.

## Amaç

Bu depo, Google Play Console'da gizlilik politikası adresi olarak kullanılacak tek sayfalık statik siteyi içerir. Depo kökündeki `index.html` doğrudan gizlilik politikasını gösterir.

## Yayın adresi

GitHub Pages etkinleştirildiğinde politika şu adreste yayımlanacaktır:

<https://madebyseu.github.io/ceparsiv-privacy/>

> GitHub Pages henüz etkin değilse bu adres gelecekteki yayın adresidir.

## GitHub Pages ile yayınlama

1. GitHub'da depo ayarlarını açın: **Settings → Pages**.
2. **Source** olarak **Deploy from a branch** seçin.
3. Branch olarak `main`, klasör olarak `/ (root)` seçip kaydedin.
4. Yayın tamamlandıktan sonra yukarıdaki adresi kontrol edin.

Site GitHub Pages'in Jekyll derlemesiyle yayınlanır. `index.html` ve `assets/` dosyalarında front matter olmadığından Jekyll bunları olduğu gibi kopyalar. `_config.yml` içindeki `exclude` listesi bu README dosyasını yayındaki siteden çıkarır; README yalnız GitHub depo sayfasında görünür.

## Teknoloji

- Saf HTML5 ve CSS
- JavaScript, harici font, CDN, analitik, reklam veya izleme kodu yoktur
- Sistem fontları ve responsive (mobil uyumlu) tek sütun yerleşim

## Dosya yapısı

```text
.
├── index.html            # Gizlilik politikası (ana sayfa)
├── assets/
│   └── css/
│       └── style.css     # Site stilleri
├── _config.yml         # Jekyll ayarı: README.md siteye konmaz
└── README.md
```

## Yerel önizleme

`index.html` dosyasını doğrudan tarayıcıda açabilirsiniz. Alternatif olarak depo kökünde basit bir yerel sunucu başlatabilirsiniz:

```bash
python3 -m http.server 8000
```

Ardından tarayıcıda <http://localhost:8000/> adresini açın.

## İletişim

madebyseu@gmail.com
