# Velvet Drop — Perfume Website

> **Scents made happy.** A playful, animated online store for a perfume brand, built with **Next.js 15** and **React 19**.

Velvet Drop is a single-page perfume shop with a 3D intro video, scroll-driven animations, a working shopping bag and checkout, and a built-in support chatbot. It runs on laptops, tablets and phones.

🌐 **Live site:** https://devoted-royalblue-chough-10.hostingersite.com/

> **Note:** Product names, prices and offers in this project are sample data.

---

## ✨ Features

### Look & feel
- **3D intro video**: a perfume bottle appears, its cap flies off, and it sprays towards the viewer. It plays once per visit, with Skip and Sound buttons.
- **Scroll story banner**: puffy 3D headline, and a bottle that tilts, sprays mist and gets wrapped in a ribbon as you scroll.
- **Perfume-bottle scroll hint** instead of the usual mouse icon.
- **Animated sections**: spraying podium bottles, pop-up product cards, sliding notes and FAQ.
- **Fully responsive** from small phones to large desktop screens, with a slide-in mobile menu.

### Shopping
- **Collection** filterable by mood (Warm, Floral, Fresh).
- **Shopping bag** with quantities and live totals.
- **Checkout** with validation: name, country, mobile number with country code, city, postal code, full address and an optional special note.
- **Cash on delivery** (card and JazzCash/Easypaisa coming soon).
- **Thank-you popup** with order number and delivery address.

### Support chatbot
- Asks for the customer's name and an optional email for offers.
- **Delivery times by zone**: Tier 1 cities in 2 days, Tier 2 in 5 days, remote areas in 10 days.
- **Parcel updates**: collects a mobile number for a call back within 2 hours.
- Answers about longevity, prices, payment, returns, gifts and samples, and suggests perfumes by mood.
- **Office hours** Mon–Sat, 9am–6pm, with a live Online/Offline status.
- **End chat** button with a thank-you message.

---

## 🛠 Tech stack

| | |
|---|---|
| Framework | Next.js 15 (App Router) |
| UI | React 19, plain CSS |
| Graphics | SVG + CSS animations; intro video made in Three.js |
| Fonts | Fredoka + Outfit (Google Fonts) |

---

## 🚀 Getting started

Requirements: Node.js 18.18 or newer.

```bash
npm install
npm run dev
```

Open http://localhost:3000

---

## ✏️ Where to edit

| What | File |
|---|---|
| Products, prices, FAQ | `data/products.js` |
| Countries, phone codes, payment methods | `data/checkout.js` |
| Chatbot answers, delivery zones, office hours | `data/bot.js` |
| Colours, fonts, animations | `app/globals.css` |
| Intro video | `public/splash.mp4`, `public/splash-wide.mp4` |

---

## 🗺 Roadmap

- [ ] Database so orders reach the seller
- [ ] Seller dashboard (orders, products, emails, shipping labels, monthly sales chart)
- [ ] Real payment gateway
- [ ] Real product photos

---

## 📱 Mobile app

A matching React Native (Expo) app with the same design, checkout and chatbot is in a separate project.

---

## 👤 Author

**Inshal Khan**
