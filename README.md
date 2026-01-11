# AI Enhanced Mobile Phones and Accessories Ecommerce Platform

A full-stack ecommerce platform built with React and Node.js, featuring AI-powered shopping experiences for mobile phones and accessories.

## 🚀 Features

### Core Ecommerce Features
- **Product Catalog**: Browse smartphones, headphones, chargers, cases, and accessories
- **Shopping Cart**: Add, remove, and manage items in your cart
- **User Authentication**: Secure login/register with JWT tokens
- **Order Management**: Complete checkout process with order tracking
- **User Profiles**: Manage personal information and view order history

### Security & Compliance
- **Data Encryption**: AES-256 encryption for sensitive PII and payment data
- **GDPR Compliance**: Consent management, data retention policies, and right to be forgotten
- **Audit Logging**: Comprehensive logging of all sensitive data access and modifications
- **Input Validation**: XSS protection, SQL injection prevention, and comprehensive validation
- **Rate Limiting**: DDoS protection with different limits for auth and payment endpoints
- **Security Headers**: Helmet.js with CSP, HSTS, and secure CORS configuration

### AI Features
- **Smart Recommendations**: Personalized product suggestions
- **AI Chatbot**: Conversational product help (via Groq)
- **Smart Filters**: AI-assisted filter suggestions
- **Trending Products**: AI route surfaces newest active products
- **Image Search (lightweight)**: Keyword inference from description/filename (no external vision dependency)

## 🛠️ Tech Stack

### Frontend
- **React 18** - Modern UI library
- **React Router DOM** - Client-side routing
- **Context API + react-query** - State and server cache
- **Axios** - HTTP client
- **Tailwind (utility classes) + CSS** - Styling with dark mode support

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication tokens
- **bcryptjs** - Password hashing
- **AES-256 Encryption** - Data encryption at rest
- **Helmet.js** - Security headers and CSP
- **express-rate-limit** - Rate limiting and DDoS protection
- **xss** - XSS prevention and input sanitization

### Development Tools
- **Nodemon** - Development server
- **CORS** - Cross-origin resource sharing
- **dotenv** - Environment variables

## 📋 Prerequisites

Before running this project, make sure you have the following installed:

- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **MongoDB** (local installation or MongoDB Atlas)

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Mobile_AI
```

### 2. Install Dependencies

Install backend dependencies:
```bash
cd backend
npm install
```

Install frontend dependencies:
```bash
cd ../frontend
npm install
```

### 3. Environment Setup

Create a `.env` file in the backend directory:

```bash
cd backend
touch .env
```

Add the following environment variables to `backend/.env`:

```env
# Database
MONGODB_URI=mongodb://localhost:27017/mobile_ai_ecommerce

# JWT
JWT_SECRET=your_super_secret_jwt_key_here

# Security
ENCRYPTION_KEY=your_64_character_hex_encryption_key_here

# Server
PORT=5000
NODE_ENV=development

# AI (optional)
GROQ_API_KEY=your_groq_key_here
GROQ_MODEL=llama-3.1-8b-instant
```

### 4. Start MongoDB

Make sure MongoDB is running on your system:

**Local MongoDB:**
```bash
# Start MongoDB service
sudo systemctl start mongod

# Or if using Homebrew on macOS
brew services start mongodb-community
```

**MongoDB Atlas:**
- Create a free account at [MongoDB Atlas](https://www.mongodb.com/atlas)
- Create a new cluster
- Get your connection string and update `MONGODB_URI` in `.env`

### 5. Seed the Database

Run the database seeding script to populate with sample data:

```bash
cd backend
npm run seed
```

This will create:
- 3 sample users (including admin)
- 8 sample products across different categories
- Properly hashed passwords

### 6. Start the Development Servers

**Start the backend server:**
```bash
cd backend
npm run dev
```
The backend will run on `http://localhost:5000`

**Start the frontend development server:**
```bash
cd frontend
npm start
```
The frontend will run on `http://localhost:3000`

## 📱 Sample Accounts

After seeding the database, you can use these accounts to test the application:

### Regular Users
- **Email:** john@example.com
- **Password:** password123

- **Email:** jane@example.com
- **Password:** password123

### Admin User
- **Email:** admin@mobileai.com
- **Password:** admin123

## 🏗️ Project Structure

```
Mobile_AI/
├── backend/
│   ├── config/
│   │   └── database.js          # MongoDB connection
│   ├── middleware/
│   │   ├── auth.js              # JWT authentication middleware
│   │   ├── audit.js             # Audit logging middleware
│   │   └── validation.js        # Input validation and sanitization
│   ├── models/
│   │   ├── User.js              # User model with encryption
│   │   ├── Product.js           # Product model
│   │   ├── Order.js             # Order model
│   │   ├── PaymentLedger.js     # Payment ledger with encryption
│   │   ├── Consent.js           # GDPR consent tracking
│   │   └── AuditLog.js          # Audit logging model
│   ├── routes/
│   │   ├── auth.js              # Authentication routes
│   │   ├── products.js          # Product routes
│   │   ├── users.js             # User routes
│   │   ├── orders.js            # Order routes
│   │   ├── payments.js          # Payment routes with audit logging
│   │   ├── ai.js                # AI features routes
│   │   └── ...
│   ├── scripts/
│   │   ├── seedDatabase.js      # Database seeding script
│   │   ├── dataRetentionCleanup.js # GDPR compliance cleanup
│   │   └── ...
│   ├── utils/
│   │   └── encryption.js        # AES-256 encryption utilities
│   ├── server.js                # Main server file with security headers
│   ├── test-security.js         # Security implementation tests
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.js        # Navigation component
│   │   │   ├── Footer.js        # Footer component
│   │   │   ├── ProductCard.js   # Product display component
│   │   │   └── ...
│   │   ├── contexts/
│   │   │   ├── AuthContext.js   # Authentication context
│   │   │   └── CartContext.js   # Shopping cart context
│   │   ├── pages/
│   │   │   ├── Home.js          # Home page
│   │   │   ├── Products.js      # Product listing
│   │   │   ├── ProductDetail.js # Product details
│   │   │   ├── Cart.js          # Shopping cart
│   │   │   ├── Checkout.js      # Checkout process
│   │   │   ├── Login.js         # Login page
│   │   │   ├── ForgotPassword.js# Forgot/reset password
│   │   │   ├── Register.js      # Registration page
│   │   │   ├── Profile.js       # User profile
│   │   │   ├── Wishlist.js      # User wishlist
│   │   │   └── AIFeatures.js    # AI features showcase
│   │   ├── services/
│   │   │   └── api.js           # API service
│   │   ├── App.js               # Main app component
│   │   └── index.js             # App entry point
│   └── package.json
└── README.md
```

## 🔧 Available Scripts

### Backend Scripts
```bash
npm start          # Start production server
npm run dev        # Start development server with nodemon
npm run seed       # Seed database with sample data
npm run test-security # Run security implementation tests
npm run cleanup-data # Run GDPR compliance data cleanup
```

### Frontend Scripts
```bash
npm start          # Start development server
npm run build      # Build for production
npm test           # Run tests
npm run eject      # Eject from Create React App
```

## 🌐 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user (protected)
- `POST /api/auth/forgot-password` - Request reset token (returns token in dev)
- `POST /api/auth/reset-password` - Reset password with token

### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get product by ID
- `POST /api/products` - Create product (admin only)
- `PUT /api/products/:id` - Update product (admin only)
- `DELETE /api/products/:id` - Delete product (admin only)

### Users
- `GET /api/users/profile` - Get user profile (protected)
- `PUT /api/users/profile` - Update user profile (protected)

### Orders
- `GET /api/orders` - Get user orders (protected)
- `POST /api/orders` - Create new order (protected)
- `GET /api/orders/:id` - Get order by ID (protected)

### AI Features
- `POST /api/ai/recommendations`
- `POST /api/ai/chatbot`
- `POST /api/ai/image-search` (description/filename keyword fallback)
- `POST /api/ai/smart-filters`
- `GET  /api/ai/trending`

### Security & Compliance
- `POST /api/consent` - Give consent for data processing
- `DELETE /api/consent/:type` - Withdraw consent
- `POST /api/users/request-deletion` - Request account deletion (GDPR)
- `GET /api/audit/logs` - View audit logs (admin only)
- `POST /api/security/test` - Run security tests (development only)

## 🎨 UI/UX Features

- **Responsive Design**: Works on desktop, tablet, and mobile
- **Modern UI**: Clean, professional design with gradients and animations
- **Dark Mode**: Global toggle in navbar; persisted to localStorage
- **Product Filtering**: Category, price range, and sorting options
- **Shopping Cart**: Real-time cart updates and quantity management
- **Checkout Process**: Multi-step checkout with form validation
- **User Dashboard**: Profile management, wishlist, and order history

## 🔒 Security & Compliance

### Data Protection
- **AES-256 Encryption**: All sensitive PII (phone, address) and payment data encrypted at rest
- **Automatic Encryption**: Data encrypted before database storage, decrypted on retrieval
- **Secure Key Management**: Environment-based encryption keys with production requirements

### GDPR Compliance
- **Consent Management**: Track user consents for data processing, marketing, and privacy policies
- **Right to be Forgotten**: Account deletion requests with 30-day grace period
- **Data Retention**: Automatic cleanup of old data (7-year retention for financial records)
- **Consent Withdrawal**: Users can withdraw consent at any time
- **Data Portability**: Structured data export capabilities

### Audit & Monitoring
- **Comprehensive Logging**: All sensitive data access and modifications logged
- **Payment Audit Trail**: Complete transaction history with tamper-proof logs
- **Security Events**: Authentication, authorization, and data access events tracked
- **Admin Monitoring**: Audit dashboard for security administrators

### Input Security
- **XSS Protection**: All user inputs sanitized and validated
- **SQL Injection Prevention**: Parameterized queries and input validation
- **Rate Limiting**: DDoS protection with different limits per endpoint type
- **Input Validation**: Comprehensive client and server-side validation

### Security Headers
- **Content Security Policy (CSP)**: Prevents XSS and data injection attacks
- **HTTP Strict Transport Security (HSTS)**: Forces HTTPS connections
- **Secure CORS**: Configured cross-origin resource sharing
- **Helmet.js**: Comprehensive security headers implementation

### Testing & Validation
- **Security Test Suite**: Automated tests for encryption, audit logging, and compliance
- **Compliance Verification**: GDPR and data protection regulation compliance checks
- **Penetration Testing Ready**: Security-first architecture for external testing

### Production Security
```bash
# Generate encryption key (64 hex characters)
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Run security tests
cd backend && node test-security.js

# Run compliance cleanup (schedule as cron job)
cd backend && node scripts/dataRetentionCleanup.js
```

## 🔮 Future Enhancements

### AI Features Implementation
- Integrate OpenAI API for chatbot functionality
- Implement image recognition for visual search
- Add machine learning for personalized recommendations
- Create price prediction algorithms

### Additional Features
- Payment gateway integration (Stripe, PayPal)
- Email delivery for password reset tokens (currently returned in dev)
- Product reviews and ratings system
- Advanced search with filters
- Multi-language support
- Progressive Web App (PWA) features

## 🐛 Troubleshooting

### Common Issues

**MongoDB Connection Error:**
- Ensure MongoDB is running
- Check the connection string in `.env`
- Verify network connectivity for MongoDB Atlas

**Port Already in Use:**
- Change the PORT in `.env` file
- Kill existing processes using the port

**Module Not Found:**
- Run `npm install` in both backend and frontend directories
- Clear npm cache: `npm cache clean --force`

**CORS Issues:**
- Ensure backend is running on the correct port
- Check CORS configuration in `server.js`

**AI routes not available:**
- `GROQ_API_KEY` is optional; AI routes mount regardless. Endpoints that need Groq handle missing keys gracefully.

**Variant stock shows 0 on product:**
- Variant stock is aggregated on the server into `product.stockQuantity`. Re-save the product after editing variants.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

For support, email support@mobileai.com or create an issue in the repository.

---

**Happy Shopping! 🛒✨**
