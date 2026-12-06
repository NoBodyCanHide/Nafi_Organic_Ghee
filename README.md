# NAFI Premium Cow Ghee — Landing Page

A responsive, Bengali-first landing page for **NAFI**, a fictional premium Bangladeshi cow ghee brand. Built as a frontend portfolio project with plain HTML, Tailwind CSS (CDN) and vanilla JavaScript.

> Traditional Bangladeshi taste with modern quality assurance. — *Pure Tradition. Honest Taste.*

## Business concept
A direct-to-consumer ghee brand for middle and upper-middle-income Bangladeshi families, health-conscious shoppers and premium grocery buyers. The page explains sourcing and preparation, shows packages, and lets visitors build an order.

## Features
- Sticky navigation, mobile menu, smooth scrolling, scroll-to-top button
- Hero, feature cards, farm-to-jar process timeline (horizontal on desktop, vertical on mobile)
- Quality panel with placeholders for batch number, lab report, certification and manufacturing date
- Four product packages with quantity selectors that pre-fill the order form
- Combo offer banner with configurable placeholder discounts
- Demo-labelled sample reviews, keyboard-friendly FAQ accordion
- Order form with Bangladesh mobile validation (`01[3-9]XXXXXXXX`, optional `+88`), live subtotal / delivery / total, and an order summary
- Optional WhatsApp message generation (button appears only when a number is configured)
- SEO title, description, Open Graph tags, lazy-loaded images, image fallbacks

## Technologies
HTML5 · Tailwind CSS (CDN) · Vanilla JavaScript · Lucide icons · Google Fonts (Hind Siliguri, Poppins)

## Project structure
```
nafi-ghee-landing-page/
├── index.html
├── README.md
├── LICENSE
└── assets/
    ├── images/   # product jars, farm, process and food photos
    └── icons/
```

## Screenshots
_Add screenshots here: `assets/images/screenshot-desktop.png`, `assets/images/screenshot-mobile.png`._

## Run locally
Open `index.html` in a browser. No build step or installation is needed (internet is required for the CDN scripts, fonts and images).

## Configure
All editable values are at the top of the `<script>` block in `index.html`:
- `CONFIG` — WhatsApp number (empty by default), delivery fees, home district
- `PRODUCTS` — names, weights, prices, descriptions
- `OFFERS`, `FAQS`, `IMG` — offers, FAQ copy and image IDs

## Deploy to GitHub Pages
1. Create a GitHub repository and push this folder to the `main` branch.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute the site is live at `https://<username>.github.io/<repo-name>/`.

## Image notes
Photos are bundled in `assets/images/` (jar-100g/250g/500g/1kg, farm-milking, lab-inspection, milk-processing, butter, ghee-spoon, filtering, packing, khichuri, polao, hero-spread, og-cover). If a file is missing the page falls back to a branded gradient tile. Swap files with the same names to change an image.

## Future improvements
- Real backend or order-management service (Google Sheets / Firebase / a small API)
- Bkash / Nagad merchant payment integration
- Real product photography, lab reports and batch lookup
- Separate Bengali and English versions, and policy pages
- Real reviews, analytics, structured data (JSON-LD)

## Disclaimer
This is a **demonstration project**. Prices, delivery fees, offers, testimonials, contact details, batch/lab/certification fields and policies are placeholders. The page makes no organic-certification, BSTI, laboratory or medical claims. Orders are not transmitted anywhere and no payments are processed.
