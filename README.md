# Feed2Field 🌱

**Connecting Food Waste to Fertilizer** - A sustainable marketplace platform linking hotels, farmers, and NGOs to reduce waste and support circular agriculture.

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ and npm
- PostgreSQL 14+
- Redis (optional, for caching)

### Installation

**1. Clone and Install**
```bash
git clone <repository-url>
cd feed2field

# Install server dependencies
cd server
npm install

# Install client dependencies
cd ../client
npm install
```

**2. Database Setup**
```bash
cd server

# Copy environment file
cp .env.example .env

# Update DATABASE_URL in .env with your PostgreSQL credentials

# Run migrations
npx prisma migrate deploy
npx prisma generate
```

**3. Configure Environment Variables**

**Server** (`server/.env`):
- Set `DATABASE_URL` to your PostgreSQL connection string
- Set `JWT_SECRET` (min 32 characters)
- Configure email (SMTP) settings
- Add Razorpay keys when ready
- Add Google OAuth credentials when ready

**Client** (`client/.env.local`):
- Copy from `client/env.example.txt`
- Update `NEXT_PUBLIC_API_URL` if deploying
- Add Razorpay/Google keys when ready

**4. Run Development Servers**

Terminal 1 - Backend:
```bash
cd server
npm run dev
# Server runs on http://localhost:5001
```

Terminal 2 - Frontend:
```bash
cd client
npm run dev
# Client runs on http://localhost:3001
```

Visit: **http://localhost:3001**

---

## 📋 Features

### ✅ Implemented
- **User Authentication**: Email/Password + Google OAuth (ready for keys)
- **Role-Based Access**: Hotel, Farmer, NGO, Event Organizer
- **Smart Filtering**: NGOs see donation food, Farmers see composting waste
- **Listing Management**: Create, browse, filter waste listings
- **Image Upload**: Multi-image uploads for waste photos
- **OTP System**: Email verification for collections
- **Dashboard**: User stats, recent activity, badges
- **Pricing Plans**: Free, Pro (₹999/mo), Enterprise
- **Legal Pages**: Privacy Policy, Terms, Cookie Policy
- **Responsive Design**: Mobile-friendly UI

### 🔄 Ready for Integration (Need API Keys)
- **Razorpay Payments**: Subscription & transaction fees
- **Google OAuth**: Social login
- **Mapbox**: Interactive map view
- **SMS OTP**: Twilio integration placeholder

---

## 💰 Revenue Model

1. **Transaction Fees**: 5-7% on successful collections
2. **Subscriptions**:
   - Free: 5 listings, 7% fee
   - Pro: Unlimited, 5% fee, ₹999/mo
   - Enterprise: Custom pricing
3. **Add-ons**:
   - Featured Listings: ₹199
   - Verification Badge: ₹499

---

## 🔑 API Keys Setup

### 1. Razorpay (Payments)
1. Sign up: https://razorpay.com
2. Get Test/Live Keys
3. Add to `server/.env` and `client/.env.local`

### 2. Google OAuth
1. Console: https://console.cloud.google.com
2. Create OAuth credentials
3. Authorized redirect: `https://yourdomain.com/api/auth/callback/google`
4. Add Client ID & Secret to both `.env` files

### 3. Gmail (Email OTP)
1. Enable 2FA on your Google account
2. Generate App Password: https://myaccount.google.com/apppasswords
3. Add to `SMTP_PASS` in `server/.env`

### 4. Mapbox (Maps)
1. Sign up: https://www.mapbox.com
2. Copy public token
3. Add to `NEXT_PUBLIC_MAPBOX_TOKEN` in `client/.env.local`

---

## 🗂 Project Structure

```
feed2field/
├── client/                  # Next.js frontend
│   ├── app/                # Pages and routes
│   ├── components/         # Reusable components
│   ├── contexts/           # Auth context
│   ├── lib/                # API utilities
│   └── public/             # Static assets (logo.jpeg)
│
├── server/                 # Node.js/Express backend
│   ├── prisma/             # Database schema & migrations
│   ├── src/
│   │   ├── controllers/    # Route handlers
│   │   ├── middleware/     # Auth, validation
│   │   ├── routes/         # API routes
│   │   └── services/       # Business logic (OTP, email)
│   └── uploads/            # User-uploaded images
│
├── DEPLOYMENT_CHECKLIST.md
├── ROLE_BASED_FILTERING.md
└── README.md
```

---

## 🔐 Security

- HTTPS enforced in production
- JWT tokens (7-day expiry)
- bcrypt password hashing
- CORS configured
- Input validation
- SQL injection protection (Prisma ORM)

---

## 🌍 Deployment

### Backend (Railway/Render/AWS)
```bash
cd server
npm run build
npm start
```

Set environment variables on hosting platform.

### Frontend (Vercel/Netlify)
```bash
cd client
npm run build
npm start
```

Update API URLs to production endpoints.

### Database (Railway PostgreSQL/AWS RDS)
```bash
npx prisma migrate deploy
```

---

## 📞 Contact

- **Email**: Feed2Field@gmail.com
- **Phone**: +91 7411690905
- **Location**: Karnataka, India

---

## 📄 License

Proprietary - All rights reserved

---

**Built with ❤️ for a sustainable future**
