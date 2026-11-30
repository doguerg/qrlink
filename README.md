<p align="center">
  <a href="./README.tr.md">Türkçe</a> · <b>English</b>
</p>

<p align="center">
  <img src="./assets/readme/hero-en.png" width="100%" alt="The one-page contact card behind the QR code on a car window">
</p>

# qrlink

The single page behind the QR code on the car window. The point is not to complain, it is to be
reachable: you blocked someone in, your lights are still on, someone touched the car. The other
side calls with one tap.

## What is on it

| Element | Behaviour |
| :--- | :--- |
| Phone button | `tel:` link, dials directly on mobile |
| WhatsApp button | `wa.me` link, the plate text comes pre-filled |
| Open ping | `dash.dogu.gen.tr/api/qr-scan?card=dogu`, a silent Telegram notification |

When the page opens, one line lands on the dashboard: which card, at what time. The visitor is never asked anything.

## Structure

A single file: `index.html`. No server, no build, no dependencies. Published through GitHub Pages or
Cloudflare Pages. Fonts come from Google Fonts (Barlow Semi Condensed, for the plate typography).

## Customising

Three places change inside `index.html`: the `tel:` number, the `wa.me` number and the `card=`
parameter. The phone and WhatsApp numbers do not have to be the same.

## Notes

- The card owner and the `card` parameter must match; the dashboard counts them separately (`dogu`, `peri`).
- The ping is swallowed by `catch`: the page still works when the dashboard is down.
