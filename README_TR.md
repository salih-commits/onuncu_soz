# Onuncu Söz — Haşir Bahsi (PWA Paketi)

Bu paket, **Onuncu Söz — Haşir Bahsi** mobil okuyucusunu telefonlara gerçek bir uygulama gibi kurulabilir (**PWA**) hâle getirir.

## Paket İçeriği

- `index.html` — Mobil öncelikli ana uygulama (tüm metin ve 128 maddelik lügat dahil)
- `manifest.json` — Uygulama adı, tema rengi, tam ekran ayarı ve ikon tanımları
- `sw.js` — Çevrimdışı önbellek ve otomatik güncelleme yöneticisi (Service Worker)
- `icons/` — Android, iOS ve masaüstü için hazırlanmış uygulama simgeleri
  - `icon-192.png` (192×192)
  - `icon-512.png` (512×512)
  - `icon-maskable-512.png` (512×512, Android uyarlanabilir ikon)
  - `apple-touch-icon.png` (180×180, iPhone/iPad)
  - `icon.svg` (vektör simge)

## Ücretsiz Yayınlama (HTTPS)

> **Önemli:** `sw.js` (çevrimdışı çalışma) güvenlik gereği yalnızca **HTTPS** adreslerinde çalışır.

### Seçenek 1: Netlify Drop (En Kolay — 1 Dakika)
1. [app.netlify.com/drop](https://app.netlify.com/drop) adresini açın.
2. ZIP dosyasından çıkardığınız klasörü sayfaya sürükleyip bırakın.
3. Size özel `https://...netlify.app` bağlantısını telefonunuzda açın.

### Seçenek 2: GitHub Pages
1. GitHub'da yeni bir depo (repository) oluşturun.
2. Bu klasördeki tüm dosyaları deponun ana dizinine yükleyin (`index.html`, `manifest.json`, `sw.js`, `icons/`).
3. Depo **Settings → Pages → Build and deployment → Source: Deploy from a branch (main / root)** seçin.
4. Oluşan `https://<kullanici>.github.io/<depo>/` bağlantısını telefonunuzda açın.

### Seçenek 3: Cloudflare Pages
1. Cloudflare kontrol panelinde **Workers & Pages → Create → Pages → Upload assets** seçin.
2. Bu klasörü yükleyip yayınlayın.

## Telefona Kurulum

- **Android (Chrome):** Sayfayı açın → **Ayarlar** sekmesindeki *"Ana Ekrana Uygulama Olarak Yükle"* butonuna veya sağ üst menü (⋮) → **Uygulamayı yükle** seçeneğine dokunun.
- **iPhone / iPad (Safari):** Sayfayı açın → alttaki **Paylaş** simgesine dokunun → **Ana Ekrana Ekle** seçin.

## Güncelleme Yaparken

İçerik veya tasarımda değişiklik yaptığınızda `sw.js` dosyasındaki ilk satırı artırın:

```js
const CACHE_NAME = "onuncu-soz-pwa-v2";
```

Böylece kullanıcılar uygulamayı açtıklarında otomatik olarak *"Yeni sürüm hazır → Yenile"* bildirimi alır.
