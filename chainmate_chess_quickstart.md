# ChainMate Chess Web App - Quick Start Guide

**🎯 Goal:** Build a desktop web application that connects to the existing ChainMate Chess backend

---

## 📦 What You're Getting

✅ **Fully functional backend API** - All endpoints ready  
✅ **PostgreSQL database** - Seeded with test data  
✅ **JWT authentication** - Login/signup working  
✅ **WebSocket server** - Real-time game updates  
✅ **Solana integration** - Devnet wallet + tokens  
✅ **Complete documentation** - Swagger at /api-docs  

---

## 🔗 Essential URLs

```
Backend API:     https://chainmate-chess.abacusai.app
API Docs:        https://chainmate-chess.abacusai.app/api-docs
WebSocket:       wss://chainmate-chess.abacusai.app
Test Account:    john@doe.com / johndoe123
```

---

## ⚡ 5-Minute Setup

### **1. Test the API (2 minutes)**

```bash
# Login to get JWT token
curl -X POST https://chainmate-chess.abacusai.app/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"john@doe.com","password":"johndoe123"}'

# You'll get back:
# { "access_token": "eyJhbG...", "user": {...} }

# Use the token for authenticated requests
curl https://chainmate-chess.abacusai.app/api/games \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

### **2. Create Next.js App (3 minutes)**

```bash
npx create-next-app@latest chainmate-web --typescript --tailwind --app
cd chainmate-web

# Install key dependencies
npm install axios socket.io-client @solana/web3.js @solana/wallet-adapter-react
npm install react-chessboard chess.js
npm install -D @types/chess.js

# Start dev server
npm run dev
```

---

## 🎯 Must-Have Features (Priority Order)

### **Priority 1: Core (Day 1-2)**
1. ✅ Login/Signup pages
2. ✅ Dashboard with user stats
3. ✅ Play chess against AI or human
4. ✅ Real-time move updates via WebSocket

### **Priority 2: Essential (Day 3-4)**
5. ✅ Tournament browsing and joining
6. ✅ Daily puzzle solver
7. ✅ Wallet connect (Solana)
8. ✅ Token balance display

### **Priority 3: Enhanced (Day 5-7)**
9. ✅ NFT marketplace
10. ✅ Leaderboards
11. ✅ Friends and chat
12. ✅ Profile customization

---

## 🏗️ Recommended Tech Stack

```typescript
// Frontend
Framework:     Next.js 14+ (App Router)
Language:      TypeScript
Styling:       Tailwind CSS + shadcn/ui
Chessboard:    react-chessboard
Move Logic:    chess.js
WebSocket:     socket.io-client
Blockchain:    @solana/web3.js
HTTP:          Axios

// State Management
Auth:          React Context + localStorage
Global:        Zustand (optional, for complex state)
```

---

## 📝 Code Snippets to Get Started

### **Authentication Setup**

```typescript
// lib/auth.ts
import axios from 'axios';

const API_URL = 'https://chainmate-chess.abacusai.app';

export const login = async (email: string, password: string) => {
  const response = await axios.post(`${API_URL}/api/auth/login`, {
    email,
    password,
  });
  const { access_token, user } = response.data;
  localStorage.setItem('token', access_token);
  localStorage.setItem('user', JSON.stringify(user));
  return { token: access_token, user };
};

export const getToken = () => localStorage.getItem('token');

export const getUser = () => {
  const user = localStorage.getItem('user');
  return user ? JSON.parse(user) : null;
};

export const logout = () => {
  localStorage.removeItem('token');
  localStorage.removeItem('user');
};
```

### **API Client Setup**

```typescript
// lib/api.ts
import axios from 'axios';
import { getToken } from './auth';

const api = axios.create({
  baseURL: 'https://chainmate-chess.abacusai.app/api',
});

// Add token to all requests
api.interceptors.request.use((config) => {
  const token = getToken();
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Handle 401 errors
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Redirect to login
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default api;
```

### **WebSocket Setup**

```typescript
// lib/socket.ts
import { io, Socket } from 'socket.io-client';
import { getToken } from './auth';

let socket: Socket | null = null;

export const connectSocket = () => {
  if (socket) return socket;
  
  socket = io('https://chainmate-chess.abacusai.app', {
    auth: {
      token: getToken(),
    },
  });
  
  socket.on('connect', () => {
    console.log('WebSocket connected');
  });
  
  socket.on('disconnect', () => {
    console.log('WebSocket disconnected');
  });
  
  return socket;
};

export const disconnectSocket = () => {
  if (socket) {
    socket.disconnect();
    socket = null;
  }
};

export const getSocket = () => socket;
```

### **Chess Game Component**

```typescript
// components/ChessBoard.tsx
'use client';

import { Chessboard } from 'react-chessboard';
import { Chess } from 'chess.js';
import { useEffect, useState } from 'react';
import { getSocket } from '@/lib/socket';
import api from '@/lib/api';

export default function ChessBoard({ gameId }: { gameId: string }) {
  const [game, setGame] = useState(new Chess());
  const [position, setPosition] = useState(game.fen());
  
  useEffect(() => {
    // Fetch game state
    api.get(`/games/${gameId}`).then((res) => {
      const { fen } = res.data;
      game.load(fen);
      setPosition(fen);
    });
    
    // Listen for opponent moves
    const socket = getSocket();
    socket?.on('game:move', (data) => {
      if (data.gameId === gameId) {
        game.load(data.fen);
        setPosition(data.fen);
      }
    });
    
    return () => {
      socket?.off('game:move');
    };
  }, [gameId]);
  
  const onDrop = async (sourceSquare: string, targetSquare: string) => {
    try {
      // Validate move locally
      const move = game.move({
        from: sourceSquare,
        to: targetSquare,
        promotion: 'q',
      });
      
      if (!move) return false; // Illegal move
      
      // Send move to backend
      await api.post(`/games/${gameId}/move`, {
        from: sourceSquare,
        to: targetSquare,
        promotion: 'q',
      });
      
      setPosition(game.fen());
      return true;
    } catch (error) {
      game.undo(); // Revert if backend rejects
      return false;
    }
  };
  
  return (
    <div className="w-full max-w-2xl mx-auto">
      <Chessboard
        position={position}
        onPieceDrop={onDrop}
        boardWidth={600}
      />
    </div>
  );
}
```

---

## 🔑 Key API Endpoints Cheat Sheet

```typescript
// Authentication
POST   /api/auth/login              { email, password }
POST   /api/signup                  { email, password, username }

// Games
GET    /api/games                   // List all games
POST   /api/games                   { blackPlayerId, timeControl }
GET    /api/games/:id               // Get game details
POST   /api/games/:id/move          { from, to, promotion? }
POST   /api/games/:id/resign

// Tournaments
GET    /api/tournaments
POST   /api/tournaments/:id/join
GET    /api/tournaments/:id/standings

// Puzzles
GET    /api/puzzles/daily
POST   /api/puzzles/solve           { puzzleId, moves }
GET    /api/puzzles/stats

// Wallet
GET    /api/wallet/balance
POST   /api/wallet/connect          { publicKey }

// Social
GET    /api/friends
POST   /api/friends/request         { receiverId }
GET    /api/chat/:conversationId
POST   /api/chat/send               { receiverId, content }

// Leaderboards
GET    /api/leaderboard/rating
GET    /api/leaderboard/puzzles
```

---

## 🎨 UI/UX Tips

### **Layout Structure:**
```
┌─────────────────────────────────────┐
│  Header: Logo, Nav, Wallet, Profile │
├─────────────────────────────────────┤
│                                     │
│                                     │
│           Main Content              │
│        (Dashboard/Game/etc)         │
│                                     │
│                                     │
├─────────────────────────────────────┤
│  Footer: Links, Socials, Copyright  │
└─────────────────────────────────────┘
```

### **Color Scheme (Recommended):**
```css
--background: #0f0f0f;        /* Dark background */
--foreground: #ededed;        /* Light text */
--primary: #7c3aed;           /* Purple accent */
--secondary: #ec4899;         /* Pink accent */
--success: #10b981;           /* Green for wins */
--error: #ef4444;             /* Red for losses */
--border: rgba(255,255,255,0.1);
```

### **Key Pages Layout:**

**Dashboard:**
- Hero section with user stats (rating, games played, win rate)
- Quick action buttons (Play Now, Daily Puzzle, Join Tournament)
- Recent games list
- Token balance widget

**Game Page:**
- Chessboard (center, large)
- Player info cards (top: opponent, bottom: you)
- Move history sidebar
- Game controls (Resign, Draw Offer)

**Marketplace:**
- Grid of NFT cards
- Filters (price, category)
- Search bar
- "Mint NFT" button

---

## ⚠️ Common Pitfalls to Avoid

1. **Token Storage:** Don't store JWT in cookies without httpOnly flag. Use localStorage for web apps.
2. **WebSocket Reconnection:** Implement auto-reconnect logic for dropped connections.
3. **Move Validation:** Always validate moves locally before sending to backend (faster UX).
4. **Error Handling:** Show user-friendly error messages, not raw API errors.
5. **Loading States:** Display spinners/skeletons during API calls.
6. **Mobile Responsiveness:** Test on mobile devices, use responsive breakpoints.

---

## 🚀 Deployment

### **Vercel (Recommended):**
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Set environment variables in Vercel dashboard:
NEXT_PUBLIC_API_URL=https://chainmate-chess.abacusai.app
NEXT_PUBLIC_WS_URL=wss://chainmate-chess.abacusai.app
```

### **Netlify:**
```bash
# Install Netlify CLI
npm i -g netlify-cli

# Deploy
netlify deploy --prod
```

---

## 📚 Additional Resources

- **Full Requirements Doc:** `chainmate_chess_web_requirements.md`
- **Database Schema:** `chainmate_chess_database_schema.prisma`
- **API Docs (Live):** https://chainmate-chess.abacusai.app/api-docs
- **React Chessboard:** https://github.com/Clariity/react-chessboard
- **Chess.js:** https://github.com/jhlywa/chess.js
- **Solana Wallet Adapter:** https://github.com/solana-labs/wallet-adapter

---

## 💬 Sample Prompt for New Agent

**Copy and paste this to start a new conversation:**

```
Create a Next.js 14 web application for ChainMate Chess that connects to the existing backend API at https://chainmate-chess.abacusai.app.

Requirements:
- TypeScript + Tailwind CSS + shadcn/ui
- JWT authentication (login at /api/auth/login)
- Interactive chess gameplay with react-chessboard
- Real-time WebSocket updates for moves
- Solana wallet integration
- Tournament browsing and joining
- Daily puzzle feature
- NFT marketplace
- Leaderboards
- Friends and chat

Test account: john@doe.com / johndoe123
API docs: https://chainmate-chess.abacusai.app/api-docs

Start with authentication, then build the chess game page with WebSocket integration. Use the detailed requirements in chainmate_chess_web_requirements.md.
```

---

**Good luck building! 🎮♟️**
