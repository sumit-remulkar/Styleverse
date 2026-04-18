# 👗 StyleVerse – AI Fashion Shopping Platform

> AI-powered fashion commerce platform with visual search, outfit styling, and personalized recommendations.

---

## 🌐 Live Demo

🚧 Coming Soon (Deployed on Vercel + Render)

---

## ✨ Key Features

* 🔍 **Visual Search**
  Upload any outfit image and find visually similar products using AI embeddings.

* 🤖 **AI Outfit Builder**
  Automatically generate complete outfits (top, bottom, shoes, accessories).

* 📏 **Smart Size Recommendation**
  Suggests best fit using height, weight, brand sizing, and preferences.

* 🎯 **Personalized Feed**
  Dynamic homepage based on user behavior (clicks, wishlist, cart).

* 🛒 **E-Commerce Flow**
  Product browsing, cart, checkout, coupons, order tracking.

* 🧑‍💼 **Admin Dashboard**
  Manage products, inventory, pricing, and analytics.

---

## 🧠 Tech Stack

| Layer    | Tech                            |
| -------- | ------------------------------- |
| Frontend | Next.js, TailwindCSS, shadcn/ui |
| Backend  | FastAPI / Node.js               |
| Database | PostgreSQL                      |
| Search   | Meilisearch / Elasticsearch     |
| AI       | CLIP Embeddings / OpenAI Vision |
| Storage  | AWS S3 / Cloudinary             |
| Auth     | JWT + OAuth                     |
| Cache    | Redis                           |

---

## 🏗️ Architecture Overview

* Microservices-based architecture
* Separate services for:

  * API
  * Recommendation Engine
  * Image Processing (Vision)
  * Background Workers
* Scalable design with caching and search indexing

---

## 📁 Project Structure

```
styleverse/
├── apps/
│   ├── web/        # User frontend (Next.js)
│   ├── admin/      # Admin dashboard
├── services/
│   ├── api/        # Backend API
│   ├── vision/     # Image similarity service
│   ├── recommendation/
│   ├── worker/     # Background jobs
├── packages/
│   ├── ui/
│   ├── types/
│   ├── config/
├── infra/
├── docs/
```

---

## 🚀 Getting Started

### 1. Clone repo

```bash
git clone https://github.com/sumit-remulkar/styleverse.git
cd styleverse
```

### 2. Install dependencies

```bash
npm install
```

### 3. Run frontend

```bash
cd apps/web
npm run dev
```

### 4. Run backend

```bash
cd services/api
uvicorn app.main:app --reload
```

---

## 📸 Screenshots (Coming Soon)

* Homepage UI
* Visual Search
* Outfit Builder
* Admin Dashboard

---

## 🎯 Why This Project?

This project demonstrates:

* Full-stack development
* AI integration in real-world applications
* Scalable system design
* Product thinking & UX

---

## 📌 Future Improvements

* Real-time recommendation engine
* AI chatbot stylist
* Voice-based fashion search
* AR try-on (long-term)

---

## 🤝 Contributions

Open to contributions, ideas, and feedback!

---

## ⭐ Show your support

If you like this project, give it a ⭐ on GitHub!
