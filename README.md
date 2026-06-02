# SonraOku — kişisel "sonra oku" kütüphanesi (PWA)

Makale, YouTube videosu ve X gönderilerini kaydet; uygulama bunları otomatik kategorilesin. Kurulabilir, çevrimdışı çalışır, verilerin tamamı cihazında (IndexedDB) durur.

## Dosyalar
- `index.html` — uygulamanın tamamı
- `manifest.webmanifest` — kurulum + paylaşım hedefi tanımı
- `sw.js` — çevrimdışı önbellek (service worker)
- `icon-192.png`, `icon-512.png`, `icon-maskable.png` — uygulama ikonları

## Çalıştırma

PWA özelliklerinin (kurulum, "Paylaş" hedefi, service worker) çalışması için **HTTPS** ya da **localhost** gerekir; dosyayı çift tıklayıp `file://` ile açmak yetmez.

### Yerelde denemek
```bash
cd sonraoku-app
python3 -m http.server 8000
```
Tarayıcıda `http://localhost:8000` aç.

### Yayına almak (önerilen)
Bu klasörü olduğu gibi statik bir yere yükle — hiç sunucu kodu yok:
- **GitHub Pages**: repoya at, Settings → Pages → kaynağı seç. (Alt yolda yayınlanır; `start_url`/`scope` `./` olduğu için sorunsuz çalışır.)
- **Netlify / Vercel / Cloudflare Pages**: klasörü sürükle-bırak.

## Telefona kurma ve "Paylaş" akışı
1. Yayındaki adresi telefon tarayıcısında aç.
2. Menüden **"Ana ekrana ekle"** de — artık bir uygulama gibi açılır.
3. Kurulumdan sonra: herhangi bir uygulamada (X, YouTube, tarayıcı) **Paylaş → SonraOku** seçeneği çıkar. Paylaştığın bağlantı doğrudan kütüphaneye düşer ve otomatik kategorize edilir.

> Not: Web Share Target (Paylaş hedefi) bugün en sağlam Android/Chrome'da çalışır. iOS Safari'de PWA kurulumu çalışır ama paylaşım hedefi desteği sınırlıdır; orada bağlantıyı kopyalayıp uygulamadaki **+ Ekle** ile yapıştırırsın.

## AI kategorizasyon
- Ayarlar (dişli simgesi) → **Anthropic API anahtarı** gir. Anahtar yalnızca cihazında saklanır.
- Anahtar varken: her kayıt için kategori + etiketler + tek cümlelik özet üretilir.
- Anahtar yokken: yerel anahtar-kelime tahminiyle kategori atanır (özet/etiket üretmez).
- İstersen Ayarlar'dan daha ucuz/hızlı bir model adı yazabilirsin.

## Bilinen sınır: içerik çekme (CORS)
Saf tarayıcı uygulaması başka sitelerden içerik çekemediği için açık bir proxy üzerinden deniyor; bazı siteler (paywall, katı koruma) yine engelleyebilir. O durumda **"Metin yapıştır"** sekmesi her zaman çalışır.

Bu sınırı tamamen kaldırmak istersen iki yol var:
1. **Tarayıcı eklentisi** — sayfanın kendi içinde çalıştığı için CORS yok; masaüstünde "sağ tık → SonraOku'ya kaydet" verir.
2. **Electron + küçük backend** — `@mozilla/readability` ile profesyonel ayıklama, CORS tamamen ortadan kalkar.

İstersen bir sonraki adımda bunlardan birini kuralım.
