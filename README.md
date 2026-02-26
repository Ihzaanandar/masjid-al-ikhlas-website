# 🕌 Masjid Al-Ikhlas — Official Website

A modern, responsive, and performance-optimized website for **Masjid Al-Ikhlas**, built with pure HTML, Tailwind CSS, and Vanilla JavaScript.

---

## ✨ Features

- **Responsive Design** — Fully optimized for mobile, tablet, and desktop
- **Sticky Navbar** — With backdrop blur and mobile hamburger menu
- **Multi-page Navigation** — Seamless linking across all pages
- **Prayer Time Display** — Prominently displayed on the homepage
- **Modular CSS** — Split into `base`, `components`, and `animations` for easy maintenance
- **Copy to Clipboard** — One-click account number copy on the Infaq page
- **Scroll-to-Top Button** — Smooth scroll button on all pages
- **Consistent Footer** — Social media links & WhatsApp contact button on every page
- **SEO Ready** — Meta tags, description, and favicon on all pages
- **Accessibility** — `aria-label` and `alt` attributes throughout

---

## 🗂️ Project Structure

```
website-masjid-V2/
├── assets/
│   ├── css/
│   │   ├── base.css          # Global styles, typography, scrollbar
│   │   ├── components.css    # Cards, buttons, shadows, patterns
│   │   └── animations.css    # Keyframes & animation utility classes
│   ├── img/
│   │   ├── hero-masjid.jpg
│   │   ├── kajian-pekanan.jpg
│   │   ├── tpa-anak-sholeh.jpg
│   │   └── dokumentasi-pembangunan.jpg
│   └── js/
│       └── main.js           # Core JavaScript (menu, tabs, animations, etc.)
├── index.html                # Homepage
├── profil.html               # Mosque profile (history, vision, board)
├── program.html              # Programs overview (activities & development)
├── program-kegiatan.html     # Activities detail page
├── program-pembangunan.html  # Construction progress page
├── infaq.html                # Donation (QRIS & bank transfer)
├── kontak.html               # Contact & location map
└── README.md
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **HTML5** | Semantic page structure |
| **Tailwind CSS** (CDN) | Utility-first styling & responsive layout |
| **Vanilla JavaScript** | Interactive UI (menus, tabs, scroll effects) |
| **Font Awesome** (CDN) | Icons |
| **Google Fonts – Inter** | Modern, clean typography |

---

## 📄 Pages

| Page | Description |
|---|---|
| `index.html` | Homepage with hero, prayer times, and Quranic verse |
| `profil.html` | About the mosque: history, vision & mission, board structure |
| `program.html` | Programs hub with tabbed view for activities & construction |
| `program-kegiatan.html` | Detailed view of regular activities (kajian, TPA, etc.) |
| `program-pembangunan.html` | Construction progress, documents, and photo gallery |
| `infaq.html` | Donation via QRIS or bank transfer (BSI) |
| `kontak.html` | Contact information and embedded Google Maps |

---

## 🚀 Getting Started

No build tools or dependencies required. Simply open with any live server:

**Option 1 — VS Code Live Server:**
1. Install the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) extension
2. Right-click `index.html` → **Open with Live Server**

**Option 2 — Python:**
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`

**Option 3 — Direct:**
Double-click `index.html` to open directly in your browser.

---

## 🔧 Customization

### Update Mosque Information
Edit the following in each HTML file:
- **Address** — Search for `Jl. Kebahagiaan No. 99` and replace with the actual address
- **WhatsApp number** — Replace `6281234567890` with the real WA number
- **Email** — Replace `sekretariat@masjidalikhlas.com`
- **Prayer times** — Update the times in `index.html` hero section

### Replace Images
Drop your real images into `assets/img/` and update the `src` attributes in the HTML files:
- `hero-masjid.jpg` — Main hero/banner image
- `kajian-pekanan.jpg` — Weekly study session photo
- `tpa-anak-sholeh.jpg` — TPA/children's class photo
- `dokumentasi-pembangunan.jpg` — Construction documentation photo

### Update QRIS
Replace the QR code `<img>` `src` in `infaq.html` with your official QRIS image path.

---

## 📱 JavaScript Features (`assets/js/main.js`)

| Function | Description |
|---|---|
| `initMobileMenu()` | Hamburger toggle with slide animation |
| `initTabs()` | Profile page tab switching |
| `initProgramTabs()` | Program page tab switching |
| `initScrollAnimations()` | Fade-in effects on scroll |
| `initNavbarEffect()` | Navbar shadow on scroll |
| `initScrollToTop()` | Scroll-to-top floating button |
| `copyRekening()` | Copy bank account number to clipboard |

---

## � Author

**Ihza Ananda Rachman**

- GitHub: [@your-username](https://github.com/your-username)

---

## �📝 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

<div align="center">
  Made with ❤️ for the Muslim community
  <br>
  <strong>Masjid Al-Ikhlas</strong>
</div>
