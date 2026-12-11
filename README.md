# QuickQR — Bento QR Studio

A fast, **100% client-side** and **offline-ready** QR code studio built in a clean Bento dashboard layout. Design custom QR codes with logos, themes, scan-safety checks, and instant high-resolution exports—with zero tracking, no sign-ups, and no expiration.

---

## Features

- **9 QR Code Types**
  - **URL** (with automatic `https://` check & one-click fix)
  - **Wi-Fi** (`WPA/WPA2`, `WEP`, or `Open`)
  - **Email** (`mailto:` with optional subject)
  - **vCard** (Full Name, Phone, Email, Company, Role/Title)
  - **Phone** (`tel:`)
  - **SMS / WhatsApp** (`sms:` or `wa.me` with pre-filled message)
  - **Location** (`geo:` coordinates with optional place label)
  - **Calendar Event** (`VCALENDAR` / `VEVENT` with start/end times)
  - **Plain Text**
- **Custom Styling & Curated Themes**
  - Custom foreground & background colors + **Transparent** background mode
  - **Module shapes:** Square, Rounded, Dots
  - **Corner eye styles:** Square, Rounded, Circular
  - **12 Curated QR Themes** + one-click **Shuffle**
- **Center Logo Studio**
  - Upload or drag-and-drop PNG, SVG, JPG, or WebP logos
  - Auto-upgrades Error Correction to **Level H (30%)** so codes stay scannable
  - Adjustable logo size, padding, and **Solid Backing** (Circle, Rounded, or Square badge with custom color)
- **Live Scan-Safety Checks**
  - Real-time **Contrast Ratio** meter & **Recovery Level** indicator with plain-English tooltips
  - Warnings for low contrast, light-on-dark (inverted) colors, and oversized logos (> 45%)
- **Saved History (Local Storage)**
  - Save designs locally (including logos & backing settings) with live mini QR thumbnails
  - Inline **Rename** nicknames and instant **Search**
- **Instant Exports**
  - **PNG** (`1024 × 1024 px`), **SVG Vector**, **Copy Image** to clipboard, and **Copy Payload**
- **Dark & Light Mode**
  - Toggle between Dark and Light mode from the header (saved automatically)
- **Offline Ready**
  - Uses local bundled [tailwind.js](tailwind.js), [qr-code-styling.js](qr-code-styling.js), and [Paris2024-Bold.otf](Paris2024-Bold.otf) so it works without an internet connection.

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## Credits

Designed by [EKD Designs](https://t.me/ekddesign).
