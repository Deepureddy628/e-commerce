<div align="center">

<img src="https://img.shields.io/badge/SmartShop-AI%20E--Commerce-6366f1?style=for-the-badge&logo=shopify&logoColor=white" alt="SmartShop AI" />

# SmartShop AI - Social E-Commerce Platform

**A full-stack academic prototype blending AI recommendations, AR try-on, blockchain review integrity, and social shopping.**

<br/>

[![React](https://img.shields.io/badge/React-19.2-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-6.2-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.x-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![Flask](https://img.shields.io/badge/Flask-3.1-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![Gemini AI](https://img.shields.io/badge/Gemini_AI-2.5_Flash-4285F4?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev)

</div>

---

## ![person](https://img.icons8.com/ios-filled/20/6366f1/user.png) Author

**Deepika Reddy**  
**Aditya Degree College**

---

## ![contents](https://img.icons8.com/ios-filled/20/6366f1/list.png) Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Authentication & Security](#authentication--security)
- [Getting Started](#getting-started)
- [API Reference](#api-reference)

---

## ![overview](https://img.icons8.com/ios-filled/20/6366f1/overview-pages-3.png) Overview

**SmartShop AI** is a full-stack academic prototype combining modern web technologies, generative AI, and social commerce:

- **Explainable AI** recommendations powered by Google Gemini
- **Augmented Reality** virtual try-on using MindAR face tracking and Three.js
- **Blockchain-backed review integrity** with SHA-256 chaining and fake-review detection
- **Social shopping** with friend system, real-time chat, and product sharing
- **Python Flask REST API** with JSON file persistence
- **React 19 + TypeScript** SPA built with Vite and Tailwind CSS

---

## ![stack](https://img.icons8.com/ios-filled/20/6366f1/layers.png) Tech Stack

### ![frontend](https://img.icons8.com/ios-filled/16/6366f1/monitor.png) Frontend

| Technology | Version | Purpose |
|---|---|---|
| ![React](https://img.shields.io/badge/-React-61DAFB?logo=react&logoColor=black&style=flat-square) | 19.2.4 | UI component library |
| ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square) | 5.8.2 | Static typing |
| ![Vite](https://img.shields.io/badge/-Vite-646CFF?logo=vite&logoColor=white&style=flat-square) | 6.2.0 | Build tool & dev server |
| ![Tailwind](https://img.shields.io/badge/-Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white&style=flat-square) | 3.x CDN | Utility-first styling |
| ![Font Awesome](https://img.shields.io/badge/-Font_Awesome-528DD7?logo=fontawesome&logoColor=white&style=flat-square) | 6.4.0 | Icon library |
| ![Three.js](https://img.shields.io/badge/-Three.js-000000?logo=threedotjs&logoColor=white&style=flat-square) | 0.149.0 | 3D WebGL rendering |
| MindAR | 1.2.5 | Face landmark AR detection |
| A-Frame | 1.4.2 | WebAR scene API |

### ![backend](https://img.icons8.com/ios-filled/16/6366f1/server.png) Backend

| Technology | Version | Purpose |
|---|---|---|
| ![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white&style=flat-square) | 3.x | Server runtime |
| ![Flask](https://img.shields.io/badge/-Flask-000000?logo=flask&logoColor=white&style=flat-square) | 3.1.0 | REST API framework |
| Flask-CORS | 5.0.1 | Cross-origin request handling |
| google-generativeai | 0.8.5 | Gemini AI SDK |

### ![storage](https://img.icons8.com/ios-filled/16/6366f1/database.png) Storage & Auth

| Layer | Technology | Detail |
|---|---|---|
| Data persistence | **JSON files** | Thread-safe atomic read/write |
| Password hashing | **SHA-256** (`hashlib`) | Passwords never stored in plain text |
| Auth flow | **JWT-style stateless** | User identity carried per request, no server sessions |
| Review integrity | **SHA-256 blockchain** | Tamper-proof chained review blocks per product |
| Media | **Static file system** | Product images, user profiles, 3D GLB models |

---

## ![features](https://img.icons8.com/ios-filled/20/6366f1/star.png) Features

### ![ai-rec](https://img.icons8.com/ios-filled/16/6366f1/artificial-intelligence.png) AI Recommendations
- Skin tone classification from selfie via Gemini Vision (Fair / Medium / Olive / Brown / Dark)
- Product-skin compatibility scoring with percentage match
- Weighted scoring: Occasion (50%) · Budget (30%) · Popularity (20%)
- Human-readable reason per recommendation ("Perfect for Wedding", "Within Budget")
- Gemini-powered shopping chatbot with structured product card responses

### ![ar](https://img.icons8.com/ios-filled/16/6366f1/augmented-reality.png) AR Try-On
- Real-time face tracking via MindAR anchored at nose bridge (landmark 168)
- 3D sunglass overlay using Three.js + A-Frame with live GLB model switching
- Fullscreen mobile-friendly camera view

### ![blockchain](https://img.icons8.com/ios-filled/16/6366f1/blockchain-technology.png) Blockchain Review Integrity
- SHA-256 linked chain per product - each block stores review hash + previous block hash
- AI-powered fake review detection via Gemini before any write
- Admin chain verification and full rebuild

### ![social](https://img.icons8.com/ios-filled/16/6366f1/conference-call.png) Social Shopping
- Friend request system (send / accept / decline)
- Persistent 1-to-1 chat with product card sharing in conversations

### ![ecommerce](https://img.icons8.com/ios-filled/16/6366f1/shopping-cart.png) E-Commerce Core
- 5+ product categories · Shopping cart · Order history · Address book
- 1–5 star reviews · Real-time search · Occasion-based filtering (Wedding, Party, Office, etc.)

### ![admin](https://img.icons8.com/ios-filled/16/6366f1/admin-settings-male.png) Admin Panel
- User management · Product CRUD + bulk restock · Category & occasion management · Review moderation

---

## ![architecture](https://img.icons8.com/ios-filled/20/6366f1/blueprint.png) Architecture

```
┌──────────────────────────────────────────────┐
│         React 19 + TypeScript SPA            │
│              Vite 6  /  Port 3000            │
│                                              │
│  App.tsx · TryOn.tsx · FaceAR.tsx           │
│  aiEngine.ts ──► Gemini API (client-side)   │
│  Three.js + MindAR (AR try-on)              │
└─────────────────┬────────────────────────────┘
                  │  /api/* proxy
                  ▼
┌──────────────────────────────────────────────┐
│           Flask REST API  /  Port 5000        │
│                                              │
│  Auth · Products · Cart · Orders            │
│  Reviews (Blockchain) · Social · Admin · AI  │
│                                              │
│  JSON file storage  (data/*.json)            │
└──────────────────────────────────────────────┘
```

Vite proxies `/api/*` to Flask so both services run without CORS issues in development.

---

## ![structure](https://img.icons8.com/ios-filled/20/6366f1/folder-tree.png) Project Structure

```
e-commerce-ai/
├── index.html            # SPA shell - Tailwind CDN, Font Awesome, import maps
├── index.tsx             # React entry point
├── App.tsx               # Root component
├── TryOn.tsx             # AR try-on modal
├── FaceAR.tsx            # MindAR face recognition wrapper
├── aiEngine.ts           # Client-side AI recommendation logic
├── types.ts              # TypeScript interfaces
├── data.ts               # Seed / mock data
├── vite.config.ts        # Vite config (proxy, env, Three.js dedup)
├── package.json
│
├── public/
│   ├── try-on.html       # Standalone A-Frame AR scene
│   └── icons/            # Payment icons (Razorpay, PhonePe, Paytm)
│
├── data/                 # 3D GLB models
│   ├── aviation_goggles_revised.glb
│   ├── futuristic_glasses__super_sun_glasses__goggles.glb
│   └── thug_life__cool_glasses__stylise_goggles.glb
│
├── app.py                # Flask API - 50+ endpoints
├── seed_data.py          # Seeds products and copies images
├── requirements.txt
│
└── data/                 # Runtime JSON store (auto-created)
    ├── products.json · users.json · cart.json · orders.json
    ├── reviews.json · review_chain.json · categories.json
    ├── occasions.json · address.json · chats.json · requests.json
    └── images/           # Seeded product images
```

---

## ![auth](https://img.icons8.com/ios-filled/20/6366f1/lock-2.png) Authentication & Security

| Aspect | Implementation |
|---|---|
| Password storage | SHA-256 hashed via `hashlib` - never plain text |
| Auth strategy | JWT-style stateless - user ID carried per request, no server sessions |
| Admin access | `is_admin` flag in user record |
| Password reset | Server-generated temporary password |
| CORS | Flask-CORS enabled for all `/api/*` routes |

Default admin login: `admin` / `admin123`

---

## ![start](https://img.icons8.com/ios-filled/20/6366f1/play.png) Getting Started

**Prerequisites:** Node.js 18+, Python 3.9+, [Google AI API Key](https://aistudio.google.com/)

### ![backend-setup](https://img.icons8.com/ios-filled/16/6366f1/server.png) Backend

```bash
pip install -r requirements.txt
echo "GEMINI_API_KEY=your_key_here" > .env.local
python seed_data.py
python app.py          # http://localhost:5000
```

### ![frontend-setup](https://img.icons8.com/ios-filled/16/6366f1/monitor.png) Frontend

```bash
npm install
npm run dev            # http://localhost:3000
```

```bash
npm run build          # production build → dist/
```

---

## ![api](https://img.icons8.com/ios-filled/20/6366f1/api.png) API Reference

All endpoints are prefixed with `/api`.

| Group | Method | Endpoint | Description |
|---|---|---|---|
| **Auth** | `POST` | `/register` | Register user |
| | `POST` | `/login` | Login |
| | `POST` | `/forgot-password` | Temporary password |
| | `POST` | `/change-password` | Update password |
| **Products** | `GET` | `/products` | List all |
| | `GET` | `/products/<id>` | Single product |
| | `POST` | `/products` | Create (admin) |
| | `PUT` | `/products/<id>` | Update (admin) |
| | `DELETE` | `/products/<id>` | Delete (admin) |
| **Cart** | `GET` | `/cart/<user_id>` | Get cart |
| | `POST` | `/cart/add` | Add item |
| | `POST` | `/cart/update` | Update quantity |
| | `DELETE` | `/cart/remove` | Remove item |
| **Orders** | `POST` | `/orders/checkout` | Place order |
| | `GET` | `/orders/<user_id>` | Order history |
| **Reviews** | `GET` | `/reviews/<product_id>` | Get reviews |
| | `POST` | `/reviews/add` | Add (blockchain write) |
| | `GET` | `/reviews/verify/<product_id>` | Verify chain |
| | `POST` | `/reviews/rebuild` | Rebuild chains (admin) |
| **Social** | `POST` | `/friends/request` | Send friend request |
| | `POST` | `/friends/respond` | Accept / decline |
| | `GET` | `/chat/<conversation_id>` | Get messages |
| | `POST` | `/chat/send` | Send message |
| | `POST` | `/share/product` | Share product in chat |
| **AI** | `POST` | `/ai/skin-tone` | Skin tone analysis |
| | `POST` | `/ai/product-fit` | Product-skin compatibility |

---

<div align="center">

**Deepika Reddy | Aditya Degree College**

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black&style=flat-square)](https://react.dev)
[![Flask](https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white&style=flat-square)](https://flask.palletsprojects.com)
[![Gemini](https://img.shields.io/badge/Gemini_AI-2.5_Flash-4285F4?logo=google&logoColor=white&style=flat-square)](https://ai.google.dev)
[![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white&style=flat-square)](https://tailwindcss.com)

</div>
