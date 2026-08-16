# Ironi Laundry App

A full-stack **laundry service management web application** built with the MERN stack. Customers can place pickup orders, track status, pay online, rate services, and file damage claims — while admins manage orders, users, feedback, and claims from a dedicated dashboard.

---

## Features

### Customer
- **Authentication** — Register and login with JWT-based sessions
- **Order placement** — Schedule pickup date/time, select services and clothing items, add special instructions
- **Order history** — View all past orders with full details
- **Repeat order** — Re-order previous laundry with one click
- **Cancel order** — Cancel pending orders before processing starts
- **Online payments** — Card, Wallet, or Cash on Delivery (COD)
- **Notifications** — Real-time alerts for order updates, payments, and pickup reminders
- **Ratings & feedback** — Rate completed orders (1–5 stars) with optional text feedback
- **Damage claims** — Submit claims with description and optional photo URL

### Admin
- **Dashboard overview** — Total users, active orders, pending claims, average rating
- **Order management** — View all orders and update status (Pending → Confirmed → Washing → Delivered)
- **User management** — View and delete user accounts
- **Ratings moderation** — Review and remove inappropriate feedback
- **Claims handling** — Approve or reject damage claims with admin response

---

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| **Frontend** | React 18, React Router v6, Axios, CSS |
| **Backend** | Node.js, Express 5, REST API |
| **Database** | MongoDB, Mongoose ODM |
| **Auth** | JWT, bcryptjs |
| **Dev Tools** | Nodemon, Create React App |

---

## Project Structure

```
Ironi-laundry-app/
├── backend/
│   ├── controllers/     # Business logic (auth, orders, admin, ratings, claims, notifications)
│   ├── middleware/      # JWT auth & admin role guards
│   ├── models/          # Mongoose schemas (User, Order, Notification, Rating, Claim)
│   ├── routes/          # API route definitions
│   ├── server.js        # Express app entry point
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/  # Login, Register, Dashboard, AdminDashboard, modals
│   │   ├── context/     # AuthContext (global auth state)
│   │   ├── App.js       # Routes & protected route guards
│   │   └── index.js
│   └── package.json
├── test-features.md     # Feature testing guide
└── README.md
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16+)
- [MongoDB](https://www.mongodb.com/) (local or Atlas)

### 1. Clone the repository

```bash
git clone https://github.com/Raisul516/Ironi-laundry-app.git
cd Ironi-laundry-app
```

### 2. Backend setup

```bash
cd backend
npm install
```

Create a `.env` file in the `backend/` folder:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/ironi-laundry
JWT_SECRET=your-secret-key-here
```

Start the backend:

```bash
npm run dev    # development (nodemon)
# or
npm start      # production
```

The API runs at `http://localhost:5000`.

### 3. Frontend setup

```bash
cd frontend
npm install
npm start
```

The app opens at `http://localhost:3000` and proxies API requests to the backend.

---

## API Endpoints

### Auth (`/api/auth`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/register` | Register a new customer |
| POST | `/login` | Login and receive JWT |
| GET | `/profile` | Get current user profile |
| PUT | `/profile` | Update profile |

### Orders (`/api/orders`) — requires auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/` | Create a new order |
| GET | `/` | Get user's order history |
| GET | `/:orderId` | Get single order |
| POST | `/repeat/:orderId` | Repeat a past order |
| PUT | `/:orderId/cancel` | Cancel a pending order |
| POST | `/:orderId/pay` | Initiate payment |
| PUT | `/:orderId/pay` | Confirm payment (Card/Wallet) |
| PUT | `/:orderId/instructions` | Update special instructions |

### Notifications (`/api/notifications`) — requires auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Get all notifications |
| GET | `/unread-count` | Get unread count |
| PUT | `/:notificationId/read` | Mark as read |
| PUT | `/mark-all-read` | Mark all as read |
| DELETE | `/:notificationId` | Delete notification |

### Ratings (`/api/ratings`) — requires auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/` | Submit or update rating |
| GET | `/order/:orderId` | Get ratings for an order |
| GET | `/order/:orderId/average` | Get average rating |
| GET | `/order/:orderId/me` | Get current user's rating |

### Claims (`/api/claims`) — requires auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/` | Submit a damage claim |
| GET | `/me` | Get user's claims |
| GET | `/order/:orderId` | Get claims for an order |

### Admin (`/api/admin`) — requires admin role
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/stats` | Dashboard statistics |
| GET | `/orders` | All orders |
| PUT | `/orders/:orderId/status` | Update order status |
| GET | `/users` | All users |
| DELETE | `/users/:userId` | Delete user |
| GET | `/ratings` | All ratings |
| DELETE | `/ratings/:ratingId` | Delete rating |
| GET | `/claims` | All claims |
| PUT | `/claims/:claimId` | Approve/reject claim |

---

## Order Flow

```
Pending → Confirmed (after payment) → Washing → Delivered
Pending → Cancelled (user cancels)
```

**Payment flow:** Pending → Paid (Card/Wallet via confirm, COD auto-confirms)

---

## Pricing

| Service | Fee (per item) |
|---------|---------------|
| Washing | ৳50 |
| Ironing | ৳30 |
| Dry Cleaning | ৳80 |
| Express Delivery | ৳100 |

**Total = total items × sum of selected service fees**

Supported clothing items include Shirt, Pants, Dress, Suit, Jacket, Sweater, T-Shirt, Jeans, Skirt, Blouse, Coat, Towel, Bed Sheet, Curtain, and Table Cloth.

---

## User Roles

| Role | Access |
|------|--------|
| `customer` | Dashboard — place orders, pay, rate, claim |
| `admin` | Admin Dashboard — manage orders, users, ratings, claims |

---

## Screenshots & Testing

See [`test-features.md`](./test-features.md) for a step-by-step guide to test all features.

---

## Author

**Raisul Islam** — [GitHub](https://github.com/Raisul516)

---

## License

ISC
