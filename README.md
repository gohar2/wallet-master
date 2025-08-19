# ZeroDev dApp - Google Login + Gasless Transactions

A complete Web3 dApp built with React and Node.js that enables users to:
- Sign in with Google OAuth
- Create smart wallets automatically
- Send gasless USDC transfers
- Execute batched approval + transfer operations

## 🚀 Features

- **Google OAuth Integration**: Seamless login with Google accounts
- **Smart Wallet Creation**: Automatic ZeroDev smart wallet setup
- **Gasless Transactions**: Send USDC without paying gas fees
- **Batch Operations**: Combine approve + transfer in a single transaction
- **Real-time Status**: Track transaction progress and history
- **Responsive Design**: Clean, modern UI that works on all devices

## 🛠 Tech Stack

### Frontend (JavaScript/React)
- React 18 with JSX
- Tailwind CSS + Radix UI components
- TanStack Query for state management
- Wouter for routing
- Vite for development and build

### Backend (JavaScript/Node.js)
- Express.js with ES modules
- In-memory storage (easily replaceable with PostgreSQL)
- RESTful API design
- CORS enabled for frontend communication

### Web3 Integration
- ZeroDev.app for smart wallets and gasless transactions
- Google OAuth for authentication
- Mock implementation (ready for real ZeroDev SDK integration)

## 📋 Prerequisites

Before running this application, you'll need:

1. **Google OAuth Credentials**
   - Go to [Google Cloud Console](https://console.cloud.google.com/)
   - Create a new project or select existing one
   - Enable Google+ API
   - Create OAuth 2.0 credentials (Web Application)
   - Add `http://localhost:5173` to authorized origins
   - Add `http://localhost:5173/auth/callback` to authorized redirect URIs

2. **ZeroDev Project** (Optional - Mock implementation included)
   - Sign up at [ZeroDev.app](https://zerodev.app/)
   - Create a new project
   - Get your Project ID and Paymaster URL

## 🚀 Local Development Setup

### 1. Clone and Setup

```bash
git clone <repository-url>
cd zerodev-dapp
```

### 2. Backend Setup

```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your configuration
npm run dev
```

The backend server will start on `http://localhost:3001`

### 3. Frontend Setup

```bash
cd frontend
npm install  
cp .env.example .env
# Edit .env with your Google OAuth credentials
npm run dev
```

The frontend will start on `http://localhost:5173`

### 4. Environment Configuration

**Backend (.env):**
```env
NODE_ENV=development
PORT=3001
SESSION_SECRET=your-super-secret-session-key-here
CORS_ORIGIN=http://localhost:5173
```

**Frontend (.env):**
```env
VITE_GOOGLE_CLIENT_ID=your_google_client_id_here
VITE_GOOGLE_REDIRECT_URI=http://localhost:5173/auth/callback
VITE_ZERODEV_PROJECT_ID=your_zerodev_project_id_here
VITE_API_URL=http://localhost:3001
```

## 📁 Project Structure

```
zerodev-dapp/
├── backend/                 # Node.js Express API
│   ├── server.js           # Main server file
│   ├── routes.js           # API routes
│   ├── storage.js          # In-memory storage
│   ├── schema.js           # Data validation schemas
│   └── package.json        # Backend dependencies
│
├── frontend/               # React frontend
│   ├── src/
│   │   ├── components/     # UI components
│   │   ├── contexts/       # React contexts
│   │   ├── hooks/          # Custom hooks
│   │   ├── lib/           # Utilities and services
│   │   └── pages/         # Route components
│   ├── index.html
│   └── package.json       # Frontend dependencies
│
└── README.md
```

## 🔧 API Endpoints

- `POST /api/auth/google` - Google OAuth login
- `PATCH /api/users/:id/wallet` - Update user wallet address
- `GET /api/users/:id/transactions` - Get user transactions
- `POST /api/transactions` - Create new transaction
- `PATCH /api/transactions/:id` - Update transaction status

## 🌐 Usage

1. **Login**: Click "Continue with Google" to authenticate
2. **Wallet Creation**: Smart wallet is automatically created after login
3. **Send Transfer**: Use the gasless transfer form to send USDC
4. **Batch Operations**: Execute approve + transfer in one transaction
5. **Track Status**: Monitor transaction progress in real-time

## 🔄 Development vs Production

This implementation includes:
- ✅ Complete UI/UX flows
- ✅ Google OAuth integration  
- ✅ Backend API with validation
- ✅ Mock ZeroDev implementation
- ⚠️ Ready for real ZeroDev SDK integration

To integrate with real ZeroDev:
1. Replace mock implementation in `frontend/src/lib/zerodev.js`
2. Install ZeroDev SDK: `npm install @zerodev/sdk`
3. Configure with your ZeroDev project credentials

## 📝 License

MIT License - see LICENSE file for details

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

---

For questions or support, please create an issue in the repository.