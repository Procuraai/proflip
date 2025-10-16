# proflip
**AI-powered UK resell profit finder**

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

## ⚙️ Folder Structure

/proflip /frontend          -> Expo (React Native) app /backend           -> Flask + Scraper + API /branding          -> Logos, splash, and assets /config            -> .env, API keys (never commit) /docs              -> Documentation and planning NEXT-STEPS.md      -> Full step-by-step setup

---

## 🛠️ Setup Instructions

### 1️⃣ Clone Repository
```bash
git clone https://github.com/<your-username>/proflip.git
cd proflip

2️⃣ Create Folders

mkdir frontend backend branding config docs

3️⃣ Add .gitignore

Create .gitignore in the root and paste the file from our setup guide.

4️⃣ Initialize Frontend

cd frontend
npx create-expo-app proflip
cd proflip
npm start

Scan the QR code in the Expo Go app to test instantly.

5️⃣ Initialize Backend

cd ../../backend
python3 -m venv venv
source venv/bin/activate
pip install flask firebase-admin beautifulsoup4 playwright
pip freeze > requirements.txt
touch app.py

6️⃣ Deploy to Render

Connect your GitHub repo to https://render.com

Deploy /backend as a web service

Build command: pip install -r requirements.txt

Start command: python app.py



---

💰 Monetisation Model

£29.99/month subscription (Stripe)

7-day free trial

Referral system (1 referral = 1 free month)

Affiliate link commissions from partnered retailers

---

⚠️ Disclaimer

> ProFlip does not guarantee profits. All product data is sourced from publicly available listings and historical resale values.
Users should verify item conditions, returns policies, and availability before purchase. proflip does not provide financial advice only information that is sourced publicy all purchases and investments are made at your own risk and proflip are not liable for any losses. 

---

👤 Founder

ProFlip was designed by ZOVAD LTD to automate and scale the UK flipping/reseller ecosystem — empowering users to discover high-margin opportunities in real time through data-driven insights and AI-assisted analysis.


---

🏁 Version 1.0.0 — MVP Build

© 2025 ProFlip. All rights reserved
