# pardusajans.com

Pardus Ajans ana alan adı (`pardusajans.com`) için statik yönlendirme sayfası.

Sayfa, Pardus Ajans'ın faaliyetlerine **Hermes Dijital** çatısı altında
(`https://hermesreklam.com/`) devam ettiğini duyurur ve 5 saniye sonra
otomatik olarak `https://hermesreklam.com/` adresine yönlendirir.

İçerik, `pardusajans.com` alan adının Ocak 2023 tarihli hosting yedeğinden
(`backup_pardusajans.com_2301161145`) statik hâliyle alınmıştır.

## İçerik

- `index.html` — yönlendirme sayfası (meta refresh: 5 sn → hermesreklam.com)
- `stylef3ee.css` — sayfa stili
- `IMG_3139.gif` — arka plan görseli
- `Pardus_280x90cm_PNG_Format.png` — Pardus Ajans logosu
- `favicon.ico` — site ikonu
- `vercel.json` — Vercel yapılandırması

## Vercel

- Proje: `pardusajans.com` (GitHub: `pardusajans/pardusajans.com` bağlı)
- Prod: https://pardusajanscom.vercel.app

> Not: `pardusajans.com` ve `www.pardusajans.com` alan adları şu an
> `pardusajans-landingpage` projesine bağlı (aktif landing sayfası).
> Bu yönlendirme sürümü alan adına taşınmak istenirse Vercel panelinden
> Domains bölümünden proje değiştirilebilir.

Statik site olarak, build adımı gerektirmeden yayınlanır:

```bash
vercel --prod
```

Proje ayarları: Framework Preset **Other**, Root Directory **.**,
Build Command yok, Output Directory **.** (proje kökü).

Yayına alındıktan sonra Vercel projesine `pardusajans.com` alan adı
eklenmelidir (Domains → Add → `pardusajans.com`).
