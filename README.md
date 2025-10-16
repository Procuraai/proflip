# proflip
AI-powered UK resell profit finder

---

## 🚀 Overview
**ProFlip** is a hands-off, AI-assisted reselling and flipping app that scrapes live data from over 100+ UK retail and marketplace sources to uncover profitable items across sneakers, collectibles, toys, apparel, sports memorabilia, tech, and more.

It automatically compares live retail prices to historical resale values, calculates confidence margins, and provides users with suggested flips, complete with affiliate links, notifications, and verified data.

---

## ⚙️ Features
✅ Scrapes 100+ trusted UK stores and marketplaces  
✅ Tracks sneakers, toys, tech, clothing, cards, and sports memorabilia  
✅ Displays real-time stock status and price changes  
✅ AI-driven **Confidence Rating %** for each flip  
✅ Suggested resale price (based on recent market data)  
✅ Push notifications for hot flips and restocks  
✅ In-app subscriptions (£29.99/month with referral rewards)  
✅ Automated affiliate integration for revenue  
✅ User dashboard with history, referrals, and saved flips  
✅ Completely automated backend and data flow  

---

## 💻 Tech Stack
| Layer | Technology | Notes |
|--------|-------------|-------|
| **Frontend** | React Native (Expo) | Cross-platform iOS + Android app |
| **Backend** | Flask (Python) | REST API + Scraper management |
| **Database** | Firebase | Free tier storage + analytics |
| **Scraping** | BeautifulSoup + Playwright | Live product and marketplace data |
| **Payments** | Stripe | £29.99/month subscription system |
| **Notifications** | OneSignal | Hot flip and restock alerts |
| **Hosting** | Render (Free Tier) | Flask backend + API deployment |

---

## 🧠 Automation Flow
1. Scraper runs every 6 hours to update data.
2. Flask backend processes new data and syncs with Firebase.
3. SmartProfit AI ranks products and updates Confidence %.
4. Users receive push notifications for high-margin items.
5. Affiliate redirect links are automatically injected.
6. Dashboard updates instantly across all user devices.

---
