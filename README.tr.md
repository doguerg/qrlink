<p align="center">
  <a href="./README.md">English</a> · <b>Türkçe</b>
</p>

<p align="center">
  <img src="./assets/readme/hero-tr.svg" width="100%" alt="Araç camındaki QR kodun açtığı statik iletişim sayfası">
</p>

# qrlink

Aracın camındaki QR kodun açtığı tek sayfa. Amaç şikâyet değil, ulaşma: park ettiğin yeri kapatmış, farların açık kalmış ya da aracına dokunulmuş — karşı taraf tek dokunuşla arar.

## Ne var

| Öğe | Davranış |
| :--- | :--- |
| Telefon düğmesi | `tel:` bağlantısı, mobilde doğrudan arama |
| WhatsApp düğmesi | `wa.me` bağlantısı, plaka metni hazır gelir |
| Açılış pingi | `dash.dogu.gen.tr/api/qr-scan?card=dogu` — sessiz Telegram bildirimi |

Sayfa açıldığında panele tek satır düşer: hangi kart, ne zaman. Ziyaretçiye hiçbir şey sorulmaz.

## Yapı

Tek dosya: `index.html`. Sunucu yok, derleme yok, bağımlılık yok. GitHub Pages ya da Cloudflare Pages üzerinden yayınlanır. Fontlar Google Fonts'tan gelir (Barlow Semi Condensed, plaka tipografisi için).

## Kişiselleştirme

`index.html` içinde üç yer değişir: `tel:` numarası, `wa.me` numarası ve `card=` parametresi. Telefon ve WhatsApp numaraları aynı olmak zorunda değil.

## Notlar

- Kart sahibi ile `card` parametresi eşleşmeli, panelde ayrı sayılıyor (`dogu`, `peri`).
- Ping `catch` ile yutulur: panel kapalıyken de sayfa çalışır.
