# ChainMate Chess - Desktop Web Application Requirements

**Date:** April 14, 2026  
**Project:** Build a desktop web application for ChainMate Chess  
**Objective:** Create a Next.js/React web app that connects to the existing ChainMate Chess backend API

---

## 🎯 Project Overview

ChainMate Chess is a blockchain-powered multiplayer chess platform with tournaments, NFTs, puzzles, social features, and a creator economy. A complete mobile app exists with a fully functional backend API. We need a **desktop web interface** that provides the same features for desktop users.

---

## 🔗 Existing Backend

### **Production API URL:**
```
https://chainmate-chess.abacusai.app
```

### **API Documentation (Swagger):**
```
https://chainmate-chess.abacusai.app/api-docs
```

### **Test Account Credentials:**
- **Email:** john@doe.com
- **Password:** johndoe123
- **Role:** Admin with full privileges

### **Authentication:**
- **Type:** JWT Bearer Token
- **Login Endpoint:** POST `/api/auth/login`
- **Signup Endpoint:** POST `/api/signup`
- **Token Header:** `Authorization: Bearer <token>`

---

## 📋 Features to Implement (All 5 Phases)

### **Phase 1: Core Chess Engine**
- ✅ User authentication (email/password)
- ✅ Multiplayer chess gameplay with WebSocket real-time updates
- ✅ Move validation using chess.js
- ✅ Glicko-2 rating system
- ✅ Game history and analysis
- ✅ User profiles with stats (wins, losses, draws, rating)

### **Phase 2: Blockchain Integration**
- ✅ Solana wallet integration (Devnet)
- ✅ $CHESS SPL token (automatic rewards for game winners - 10 CHESS)
- ✅ NFT minting using Metaplex
- ✅ NFT marketplace (buy/sell with SOL or CHESS tokens)
- ✅ Wallet balance display (SOL + CHESS)

### **Phase 3: Tournaments & Social**
- ✅ Tournament system (Swiss, Round-Robin, Knockout formats)
- ✅ Entry fees and prize distribution (60/30/10 split)
- ✅ Friend system (send/accept requests)
- ✅ Real-time chat
- ✅ Achievements system (17 predefined achievements)
- ✅ Leaderboards (rating, puzzles, tournaments)

### **Phase 4: Creator Economy**
- ✅ Creator program (application system, stream tracking)
- ✅ Stream rewards (25 CHESS for 60+ minute streams)
- ✅ Referral system (unique codes, 50 CHESS after 10 games)
- ✅ Premium shop (13 items: avatars, themes, titles)
- ✅ Club system (create/join clubs, 200 CHESS creation fee)

### **Phase 5: Polish & Enhancements**
- ✅ Daily puzzle system (rating-based, +5 CHESS per solve)
- ✅ Puzzle streaks (7-day: +50 CHESS, 30-day: +200 CHESS)
- ✅ Push notifications (Expo - mobile only, but web can use browser notifications)
- ✅ PGN game export
- ✅ User preferences (theme, notifications)
- ✅ Settings management

---

## 🗄️ Database Schema (PostgreSQL)

### **Core Models:**

```prisma
model User {
  id                    String              @id @default(uuid())
  email                 String              @unique
  username              String?             @unique
  passwordHash          String?
  rating                Float               @default(1500)
  rd                    Float               @default(350)
  volatility            Float               @default(0.06)
  gamesPlayed           Int                 @default(0)
  web3Address           String?             @unique
  createdAt             DateTime            @default(now())
  updatedAt             DateTime            @updatedAt
  
  // Relations
  gamesAsWhite          Game[]              @relation("WhitePlayer")
  gamesAsBlack          Game[]              @relation("BlackPlayer")
  friendshipsInitiated  Friendship[]        @relation("UserFriendships")
  friendshipsReceived   Friendship[]        @relation("FriendFriendships")
  friendRequestsSent    FriendRequest[]     @relation("Requester")
  friendRequestsReceived FriendRequest[]    @relation("Receiver")
  messagesSent          ChatMessage[]       @relation("Sender")
  messagesReceived      ChatMessage[]       @relation("Receiver")
  achievements          UserAchievement[]
  tournamentPlayers     TournamentPlayer[]
  creatorProfile        CreatorProfile?
  referralsGiven        Referral[]          @relation("Referrer")
  referralsReceived     Referral[]          @relation("Referred")
  purchases             UserPurchase[]
  clubMemberships       ClubMember[]
  clubsOwned            Club[]              @relation("Owner")
  userPuzzles           UserPuzzle[]
  puzzleStreak          PuzzleStreak?
  
  // Phase 5 fields
  expoPushToken         String?
  notificationsEnabled  Boolean             @default(true)
  themePreference       String              @default("dark")
  onboardingCompleted   Boolean             @default(false)
}

model Game {
  id            String      @id @default(uuid())
  whitePlayerId String
  blackPlayerId String
  status        String      @default("pending")
  result        String?
  pgn           String      @db.Text
  fen           String      @default("rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR w KQkq - 0 1")
  timeControl   String      @default("10+0")
  rated         Boolean     @default(true)
  tournamentId  String?
  createdAt     DateTime    @default(now())
  updatedAt     DateTime    @updatedAt
  
  whitePlayer   User        @relation("WhitePlayer", fields: [whitePlayerId], references: [id])
  blackPlayer   User        @relation("BlackPlayer", fields: [blackPlayerId], references: [id])
  tournament    Tournament? @relation(fields: [tournamentId], references: [id])
}

model Tournament {
  id              String              @id @default(uuid())
  name            String
  format          String
  status          String              @default("upcoming")
  startTime       DateTime
  endTime         DateTime?
  maxPlayers      Int
  entryFee        Int                 @default(0)
  prizePool       Int                 @default(0)
  currentRound    Int                 @default(0)
  createdAt       DateTime            @default(now())
  updatedAt       DateTime            @updatedAt
  
  players         TournamentPlayer[]
  matches         TournamentMatch[]
  games           Game[]
}

model Puzzle {
  id          String        @id @default(uuid())
  fen         String
  moves       String
  rating      Int
  category    String
  difficulty  String
  createdAt   DateTime      @default(now())
  
  userPuzzles UserPuzzle[]
}

model NFTListing {
  id          String    @id @default(uuid())
  mintAddress String    @unique
  name        String
  description String
  imageUrl    String
  price       Float
  currency    String    @default("SOL")
  seller      String
  status      String    @default("active")
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
}

model CreatorProfile {
  id                String          @id @default(uuid())
  userId            String          @unique
  status            String          @default("pending")
  applicationReason String
  approvedAt        DateTime?
  totalStreams      Int             @default(0)
  totalStreamMinutes Int            @default(0)
  createdAt         DateTime        @default(now())
  
  user              User            @relation(fields: [userId], references: [id])
  streams           StreamSession[]
}

model ReferralCode {
  id        String     @id @default(uuid())
  code      String     @unique
  createdBy String
  uses      Int        @default(0)
  createdAt DateTime   @default(now())
  
  referrals Referral[]
}

model ShopItem {
  id          String         @id @default(uuid())
  name        String
  description String
  category    String
  price       Int
  imageUrl    String?
  available   Boolean        @default(true)
  createdAt   DateTime       @default(now())
  
  purchases   UserPurchase[]
}

model Club {
  id          String       @id @default(uuid())
  name        String       @unique
  description String
  ownerId     String
  memberCount Int          @default(1)
  createdAt   DateTime     @default(now())
  
  owner       User         @relation("Owner", fields: [ownerId], references: [id])
  members     ClubMember[]
}
```

---

## 🔌 Key API Endpoints

### **Authentication**
```
POST   /api/signup                    - Create new account
POST   /api/auth/login                - Login user
GET    /api/user/preferences          - Get user preferences
PATCH  /api/user/preferences          - Update preferences
```

### **Chess Games**
```
GET    /api/games                     - List all games
POST   /api/games                     - Create new game
GET    /api/games/:id                 - Get game details
POST   /api/games/:id/move            - Make a move
POST   /api/games/:id/resign          - Resign game
GET    /api/user/games/history        - Get user's game history
GET    /api/user/games/:gameId/pgn    - Export game as PGN
```

### **Tournaments**
```
GET    /api/tournaments               - List tournaments
POST   /api/tournaments               - Create tournament
GET    /api/tournaments/:id           - Get tournament details
POST   /api/tournaments/:id/join      - Join tournament
GET    /api/tournaments/:id/standings - Get standings
```

### **Puzzles**
```
GET    /api/puzzles/daily             - Get daily puzzle
POST   /api/puzzles/solve             - Submit puzzle solution
GET    /api/puzzles/stats             - Get user puzzle stats
GET    /api/puzzles/leaderboard       - Get puzzle leaderboard
```

### **Blockchain/Wallet**
```
GET    /api/wallet/balance            - Get SOL and CHESS balances
POST   /api/wallet/connect            - Connect Solana wallet
POST   /api/tokens/airdrop            - Airdrop tokens (devnet)
```

### **NFT Marketplace**
```
GET    /api/nft/marketplace           - List all NFTs for sale
GET    /api/nft/my-nfts               - Get user's NFTs
POST   /api/nft/mint                  - Mint new NFT
POST   /api/nft/list                  - List NFT for sale
POST   /api/nft/buy                   - Buy NFT
DELETE /api/nft/delist/:mintAddress  - Delist NFT
```

### **Social Features**
```
POST   /api/friends/request           - Send friend request
POST   /api/friends/accept/:id        - Accept friend request
GET    /api/friends                   - Get friends list
GET    /api/chat/conversations        - Get chat conversations
POST   /api/chat/send                 - Send chat message
GET    /api/chat/:conversationId      - Get chat messages
```

### **Leaderboards**
```
GET    /api/leaderboard/rating        - Top rated players
GET    /api/leaderboard/puzzles       - Top puzzle solvers
GET    /api/leaderboard/tournaments   - Tournament winners
```

### **Achievements**
```
GET    /api/achievements              - List all achievements
GET    /api/achievements/user         - Get user's achievements
```

### **Creator Program**
```
POST   /api/creator/apply             - Apply to creator program
GET    /api/creator/profile           - Get creator profile
POST   /api/creator/stream/start      - Start stream session
POST   /api/creator/stream/end        - End stream session
GET    /api/creator/dashboard         - Get creator stats
```

### **Referrals**
```
POST   /api/referral/generate         - Generate referral code
GET    /api/referral/my-code          - Get user's referral code
GET    /api/referral/stats            - Get referral stats
```

### **Shop**
```
GET    /api/shop/items                - List shop items
POST   /api/shop/purchase             - Purchase item
GET    /api/shop/my-purchases         - Get user's purchases
```

### **Clubs**
```
GET    /api/clubs                     - List all clubs
POST   /api/clubs                     - Create club
GET    /api/clubs/:id                 - Get club details
POST   /api/clubs/:id/join            - Join club
DELETE /api/clubs/:id/leave           - Leave club
```

### **WebSocket Events**
```
ws://chainmate-chess.abacusai.app (WebSocket connection)

Events:
- game:move        - Real-time move updates
- game:end         - Game finished
- chat:message     - New chat message
- tournament:start - Tournament started
- notification     - Push notification
```

---

## 🎨 Design Requirements

### **Technology Stack (Recommended):**
- **Framework:** Next.js 14+ (App Router)
- **Language:** TypeScript
- **UI Library:** shadcn/ui + Tailwind CSS
- **Chessboard:** react-chessboard or chess.js + custom board
- **WebSocket:** socket.io-client
- **Blockchain:** @solana/web3.js + @solana/wallet-adapter-react
- **State Management:** React Context or Zustand
- **HTTP Client:** Axios

### **Key Pages to Build:**

1. **Landing Page** - Marketing page with features, CTA
2. **Login/Signup** - Authentication forms
3. **Dashboard** - User stats, recent games, quick actions
4. **Play Chess** - Interactive chessboard with move validation
5. **Game Lobby** - Find opponents, create games
6. **Tournaments** - Browse, join, view standings
7. **Puzzles** - Daily puzzle, puzzle rush, stats
8. **NFT Marketplace** - Browse, buy, sell NFTs
9. **Profile** - User profile, stats, achievements
10. **Leaderboards** - Rating, puzzles, tournaments
11. **Social** - Friends list, chat interface
12. **Shop** - Browse and purchase premium items
13. **Clubs** - Browse, create, manage clubs
14. **Creator Dashboard** - Stream stats, earnings
15. **Referrals** - Referral code, stats
16. **Settings** - Preferences, theme, notifications

### **UI/UX Guidelines:**
- **Modern chess aesthetic** - Clean, professional, dark theme preferred
- **Responsive design** - Desktop-first but mobile-friendly
- **Real-time updates** - WebSocket for live game moves, chat
- **Interactive chessboard** - Drag-and-drop pieces, legal move highlights
- **Clear feedback** - Loading states, success/error messages
- **Wallet integration** - Prominent wallet connect button, balance display
- **Token economy visibility** - Show CHESS rewards, balances throughout

---

## 🔐 Authentication Flow

1. User logs in via `/api/auth/login` with email/password
2. Backend returns JWT token
3. Store token in localStorage or cookies
4. Include token in all API requests: `Authorization: Bearer <token>`
5. Implement token refresh if needed
6. Handle 401 errors by redirecting to login

---

## 🎮 Chess Game Flow

1. **Create Game:**
   - POST `/api/games` with opponent selection
   - Backend creates game, assigns colors
   - Redirect to game page

2. **Play Game:**
   - Connect to WebSocket
   - Display chessboard with current FEN position
   - User makes move → Validate locally → POST `/api/games/:id/move`
   - Backend validates, updates game state, broadcasts to opponent
   - Listen for `game:move` events for opponent moves
   - Update board in real-time

3. **End Game:**
   - Checkmate/stalemate detected → Backend updates game status
   - Winner receives 10 CHESS tokens automatically
   - Display result modal with stats

---

## 🪙 Token Economy Integration

### **$CHESS Token Rewards:**
- Game win: **10 CHESS**
- Puzzle solved: **5 CHESS**
- 7-day puzzle streak: **50 CHESS**
- 30-day puzzle streak: **200 CHESS**
- Stream 60+ minutes: **25 CHESS**
- Referral completes 10 games: **50 CHESS**

### **Token Usage:**
- Tournament entry fees (variable)
- Club creation: **200 CHESS**
- Shop items: **50-500 CHESS**
- NFT marketplace (SOL or CHESS)

### **Wallet Display:**
- Show SOL and CHESS balances prominently
- Wallet connect button (Phantom, Solflare)
- Transaction history
- Airdrop button for devnet testing

---

## 🧩 Special Features

### **Daily Puzzle:**
- Fetch from `/api/puzzles/daily`
- Display chessboard with puzzle FEN
- User plays moves to solve
- Submit solution to `/api/puzzles/solve`
- Show success/failure with reward notification

### **WebSocket Real-time:**
- Connect on app mount
- Listen for:
  - `game:move` - Update chessboard
  - `chat:message` - Update chat
  - `tournament:start` - Show notification
  - `game:end` - Show game result

### **NFT Minting:**
- Form to create NFT (name, description, image upload)
- POST `/api/nft/mint` with data
- Show minting progress
- Display newly minted NFT

### **Tournament Brackets:**
- Fetch tournament details
- Display based on format:
  - Swiss: Standings table with points
  - Round-Robin: Full matrix of games
  - Knockout: Bracket visualization

---

## 🚀 Critical Requirements

### **MUST HAVE:**
1. ✅ **JWT authentication** - Store and use tokens properly
2. ✅ **WebSocket connection** - Real-time game updates
3. ✅ **Interactive chessboard** - Drag-and-drop, legal moves
4. ✅ **Solana wallet integration** - Connect Phantom/Solflare
5. ✅ **Responsive design** - Works on all screen sizes
6. ✅ **Error handling** - Graceful failures, user feedback
7. ✅ **Loading states** - Show spinners/skeletons
8. ✅ **API error handling** - Handle 401, 404, 500, etc.

### **NICE TO HAVE:**
1. ⭐ **Move sound effects** - Audio for moves, captures, check
2. ⭐ **Game analysis** - Post-game move review
3. ⭐ **Spectator mode** - Watch ongoing games
4. ⭐ **Chess clock** - Visual timer for timed games
5. ⭐ **Move history sidebar** - List of all moves in notation
6. ⭐ **Profile customization** - Avatars, bios, themes

---

## 📊 Sample API Responses

### **Login Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "uuid",
    "email": "john@doe.com",
    "username": "john",
    "rating": 1500,
    "gamesPlayed": 10
  }
}
```

### **Game Details:**
```json
{
  "id": "uuid",
  "whitePlayer": { "id": "uuid", "username": "john", "rating": 1500 },
  "blackPlayer": { "id": "uuid", "username": "jane", "rating": 1480 },
  "status": "ongoing",
  "fen": "rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR b KQkq e3 0 1",
  "pgn": "1. e4",
  "timeControl": "10+0",
  "createdAt": "2026-04-14T10:00:00Z"
}
```

### **Wallet Balance:**
```json
{
  "solBalance": 2.5,
  "chessBalance": 150,
  "walletAddress": "7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU"
}
```

### **Puzzle Response:**
```json
{
  "id": "uuid",
  "fen": "r1bqkb1r/pppp1ppp/2n2n2/4p3/2B1P3/5N2/PPPP1PPP/RNBQK2R w KQkq - 4 4",
  "moves": "f3g5 d8g5 d1f3",
  "rating": 1500,
  "category": "tactics",
  "difficulty": "medium"
}
```

---

## 🎯 Success Criteria

### **Functional:**
- ✅ Users can login and play chess games
- ✅ Real-time moves appear for both players
- ✅ Tournaments can be created and joined
- ✅ Puzzles can be solved and rewards received
- ✅ NFTs can be minted, listed, and purchased
- ✅ Wallets can be connected and balances displayed
- ✅ Friends can be added and chat works
- ✅ Leaderboards display correctly
- ✅ All API endpoints integrate properly

### **Technical:**
- ✅ No console errors
- ✅ Fast page loads (<3s)
- ✅ Responsive on all screen sizes
- ✅ Proper error handling
- ✅ WebSocket reconnection logic
- ✅ Secure token storage
- ✅ TypeScript with proper types

### **UX:**
- ✅ Intuitive navigation
- ✅ Clear visual feedback
- ✅ Smooth animations
- ✅ Professional design
- ✅ Accessible (WCAG AA)

---

## 📝 Notes for the New Agent

1. **Backend is fully functional** - All endpoints work, database is seeded with test data
2. **Test account available** - Use john@doe.com / johndoe123 for testing
3. **Solana is on Devnet** - Use devnet wallets and tokens
4. **WebSocket at same URL** - ws://chainmate-chess.abacusai.app
5. **15 puzzles seeded** - Ready to use in puzzle feature
6. **13 shop items available** - Pre-populated shop
7. **17 achievements defined** - Achievement system ready
8. **API docs are complete** - Check /api-docs for full reference

---

## 🚀 Getting Started

1. **Review API documentation:** https://chainmate-chess.abacusai.app/api-docs
2. **Test login with curl:**
   ```bash
   curl -X POST https://chainmate-chess.abacusai.app/api/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email":"john@doe.com","password":"johndoe123"}'
   ```
3. **Create Next.js app** with TypeScript
4. **Install dependencies:** shadcn/ui, react-chessboard, @solana/web3.js, socket.io-client
5. **Build authentication flow** first
6. **Implement chess game UI** with WebSocket
7. **Add remaining features** incrementally
8. **Test thoroughly** with multiple users
9. **Deploy to production**

---

## 📞 Questions?

If you need clarification on:
- API endpoints → Check /api-docs
- Database schema → See Prisma models above
- Features → Review the 5 phases breakdown
- Test data → Use test account or create new users

**The backend is production-ready. Your job is to build a beautiful, functional web interface that brings ChainMate Chess to desktop users!** ♟️🚀
