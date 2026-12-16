# Ironi Laundry App

**A laundry service web app.** Customers book a pickup, pay, track their order and rate the service. Admins manage orders, users, reviews and damage claims from a dashboard.

## What it does

**For customers**
- Book a pickup: date, time, services (wash, iron, dry clean, express) and clothing items.
- Track each order: Pending → Confirmed → Washing → Delivered.
- Pay by card, wallet or cash on delivery.
- Repeat a past order in one click, or cancel one that hasn't started.
- Get notifications about orders and payments.
- Rate an order, or file a damage claim.

**For admins**
- See totals: users, active orders, open claims, average rating.
- Update order status, manage users, remove bad reviews, approve or reject claims.

## Tech stack

| Part | Built with |
|---|---|
| Website | React, React Router, Axios |
| API | Node.js, Express, REST |
| Database | MongoDB with Mongoose |
| Login | JWT, bcrypt, separate customer and admin roles |

## Run it locally

Needs Node.js 16+ and MongoDB.

```
cd backend
npm install
npm run dev          # API on http://localhost:5000

cd frontend
npm install
npm start            # website on http://localhost:3000
```

Create `backend/.env`:

```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/ironi-laundry
JWT_SECRET=any_long_random_text
```

To try every feature step by step, see [test-features.md](test-features.md).

Raisul Islam, [GitHub](https://github.com/Raisul516)
