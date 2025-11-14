# Development Setup Guide

Complete guide to set up your local development environment for the Stablecoin Bank project.

---

## 📋 Prerequisites Checklist

Before you begin, ensure you have:

- [ ] **macOS** (for iOS development) or **Linux/Windows** (Android only)
- [ ] **Node.js** 18+ ([nvm](https://github.com/nvm-sh/nvm) recommended)
- [ ] **pnpm** 8+ (`npm install -g pnpm`)
- [ ] **Docker Desktop** (for local services)
- [ ] **Git** (latest version)

### For iOS Development
- [ ] **macOS** 13+ (Ventura or later)
- [ ] **Xcode** 15+ (from App Store)
- [ ] **CocoaPods** (`sudo gem install cocoapods`)
- [ ] **iOS Simulator** (comes with Xcode)

### For Android Development
- [ ] **Android Studio** (latest version)
- [ ] **Android SDK** (API 33+)
- [ ] **Android Emulator** or physical device
- [ ] **Java JDK** 17+ (comes with Android Studio)

---

## 🚀 Step-by-Step Setup

### 1. Install Node.js & pnpm

```bash
# Using nvm (recommended)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 18
nvm use 18

# Install pnpm globally
npm install -g pnpm

# Verify installations
node --version  # Should be v18.x.x
pnpm --version  # Should be 8.x.x
```

---

### 2. Clone Repository

```bash
# Clone the repo
git clone https://github.com/yourorg/stablecoinneobank.git
cd stablecoinneobank

# Install dependencies
pnpm install

# This will install all packages in the monorepo
```

---

### 3. Setup Local Services (Docker)

Create a `docker-compose.yml` file:

```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    container_name: stablecoin-postgres
    ports:
      - '5432:5432'
    environment:
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: dev123
      POSTGRES_DB: stablecoin_bank
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U dev']
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: stablecoin-redis
    ports:
      - '6379:6379'
    volumes:
      - redis_data:/data
    healthcheck:
      test: ['CMD', 'redis-cli', 'ping']
      interval: 10s
      timeout: 3s
      retries: 5

  adminer:
    image: adminer
    container_name: stablecoin-adminer
    ports:
      - '8080:8080'
    depends_on:
      - postgres

volumes:
  postgres_data:
  redis_data:
```

Start services:

```bash
# Start all services
docker-compose up -d

# Verify they're running
docker-compose ps

# Expected output:
# NAME                  STATUS
# stablecoin-postgres   Up (healthy)
# stablecoin-redis      Up (healthy)
# stablecoin-adminer    Up

# Access Adminer (DB UI) at http://localhost:8080
# Server: postgres
# Username: dev
# Password: dev123
# Database: stablecoin_bank
```

---

### 4. Environment Variables

Create `.env.local` file in the root:

```bash
# Copy example env
cp .env.example .env.local

# Edit with your values
nano .env.local
```

**Required for local development**:

```bash
# .env.local

#############
# BASICS
#############
NODE_ENV=development
LOG_LEVEL=debug

#############
# DATABASE
#############
DATABASE_URL=postgresql://dev:dev123@localhost:5432/stablecoin_bank
REDIS_URL=redis://localhost:6379

#############
# BLOCKCHAIN (Get from Alchemy)
#############
# Sign up at https://www.alchemy.com/
ALCHEMY_API_KEY=your_alchemy_key_here
ARBITRUM_RPC_URL=https://arb-mainnet.g.alchemy.com/v2/${ALCHEMY_API_KEY}

# Optional: Backup providers
INFURA_API_KEY=your_infura_key
QUICKNODE_RPC_URL=your_quicknode_url

#############
# TURNKEY (Auth & Keys)
#############
# Sign up at https://www.turnkey.com/
TURNKEY_API_PUBLIC_KEY=your_public_key
TURNKEY_API_PRIVATE_KEY=your_private_key
TURNKEY_ORG_ID=your_org_id

#############
# CIRCLE (Fiat - Use Sandbox)
#############
# Sign up at https://developers.circle.com/
CIRCLE_API_KEY=your_circle_sandbox_key
CIRCLE_MASTER_WALLET_ID=your_wallet_id
CIRCLE_ENVIRONMENT=sandbox

#############
# STRIPE (Payments - Use Test Mode)
#############
# Sign up at https://stripe.com/
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

#############
# PERSONA (KYC - Use Sandbox)
#############
# Sign up at https://withpersona.com/
PERSONA_API_KEY=your_persona_sandbox_key
PERSONA_TEMPLATE_ID=your_template_id
PERSONA_ENVIRONMENT=sandbox

#############
# PLAID (Bank Linking - Use Sandbox)
#############
# Sign up at https://plaid.com/
PLAID_CLIENT_ID=your_client_id
PLAID_SECRET=your_sandbox_secret
PLAID_ENVIRONMENT=sandbox

#############
# JWT & SECURITY
#############
JWT_SECRET=$(openssl rand -base64 32)
JWT_EXPIRES_IN=7d
ENCRYPTION_KEY=$(openssl rand -base64 32)

#############
# MONITORING (Optional for local)
#############
SENTRY_DSN=your_sentry_dsn  # Leave empty for local
MIXPANEL_TOKEN=your_token    # Leave empty for local

#############
# MOBILE APP
#############
API_URL=http://localhost:3000
WS_URL=ws://localhost:3000
```

---

### 5. Database Setup

```bash
# Navigate to backend
cd apps/backend

# Install Prisma CLI (if not already)
pnpm add -D prisma

# Generate Prisma client
pnpm prisma generate

# Run migrations
pnpm prisma migrate dev --name init

# Seed database (optional)
pnpm prisma db seed

# Open Prisma Studio (DB GUI)
pnpm prisma studio
# Opens at http://localhost:5555
```

**Create initial migration**:

```bash
# apps/backend/prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id              String    @id @default(uuid())
  createdAt       DateTime  @default(now())
  updatedAt       DateTime  @updatedAt
  email           String?   @unique
  name            String?
  kycStatus       String    @default("none")
  kycTier         Int       @default(0)
  turnkeyUserId   String    @unique
  wallets         Wallet[]
  transactions    Transaction[]
  contacts        Contact[]
  fiatTransactions FiatTransaction[]
}

model Wallet {
  id              String   @id @default(uuid())
  userId          String
  address         String
  chain           String
  publicKey       String
  turnkeyWalletId String
  createdAt       DateTime @default(now())

  user            User     @relation(fields: [userId], references: [id])

  @@unique([address, chain])
  @@index([userId])
}

model Transaction {
  id            String    @id @default(uuid())
  hash          String    @unique
  userId        String
  fromAddress   String
  toAddress     String
  amount        Decimal   @db.Decimal(36, 18)
  fee           Decimal?  @db.Decimal(36, 18)
  chain         String
  status        String    @default("pending")
  type          String
  createdAt     DateTime  @default(now())
  confirmedAt   DateTime?
  blockNumber   BigInt?

  user          User      @relation(fields: [userId], references: [id])

  @@index([userId])
  @@index([hash])
  @@index([fromAddress])
  @@index([toAddress])
}

model Contact {
  id        String   @id @default(uuid())
  userId    String
  name      String
  address   String
  createdAt DateTime @default(now())

  user      User     @relation(fields: [userId], references: [id])

  @@unique([userId, address])
  @@index([userId])
}

model FiatTransaction {
  id              String    @id @default(uuid())
  userId          String
  type            String
  fiatAmount      Decimal   @db.Decimal(12, 2)
  fiatCurrency    String    @default("USD")
  cryptoAmount    Decimal   @db.Decimal(36, 18)
  fee             Decimal   @db.Decimal(12, 2)
  status          String
  provider        String?
  providerTxId    String?
  createdAt       DateTime  @default(now())
  completedAt     DateTime?

  user            User      @relation(fields: [userId], references: [id])

  @@index([userId])
}
```

Run migration:
```bash
pnpm prisma migrate dev --name initial_schema
```

---

### 6. Backend Development

```bash
# From root directory
cd apps/backend

# Start development server
pnpm dev

# Server starts at http://localhost:3000
# API docs at http://localhost:3000/docs (if Swagger enabled)

# Test API
curl http://localhost:3000/health
# Expected: { "status": "ok", "timestamp": "..." }
```

**Backend folder structure**:
```bash
apps/backend/
├── src/
│   ├── index.ts           # Entry point
│   ├── app.ts             # Fastify app setup
│   ├── routes/            # API routes
│   │   ├── wallet.ts
│   │   ├── transaction.ts
│   │   └── fiat.ts
│   ├── services/          # Business logic
│   │   ├── wallet.service.ts
│   │   ├── transaction.service.ts
│   │   └── blockchain.service.ts
│   ├── middleware/        # Middleware
│   │   ├── auth.ts
│   │   └── error.ts
│   └── utils/             # Utilities
├── prisma/
│   └── schema.prisma      # Database schema
├── tests/
└── package.json
```

---

### 7. Mobile App Development

#### iOS Setup

```bash
# Navigate to mobile app
cd apps/mobile

# Install dependencies
pnpm install

# Install iOS pods
cd ios
pod install
cd ..

# Start Metro bundler
pnpm start

# In another terminal, run iOS app
pnpm ios

# Or specify simulator
pnpm ios --simulator="iPhone 15 Pro"
```

**Troubleshooting iOS**:
```bash
# Clean build
cd ios
rm -rf build
rm -rf ~/Library/Caches/CocoaPods
pod deintegrate
pod install
cd ..

# Rebuild
pnpm ios
```

#### Android Setup

```bash
# Ensure Android SDK is installed
# In Android Studio: Tools → SDK Manager

# Set ANDROID_HOME environment variable
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
export PATH=$PATH:$ANDROID_HOME/platform-tools

# Add to ~/.zshrc or ~/.bash_profile

# Start emulator (or use physical device)
# In Android Studio: Tools → Device Manager → Play

# Run app
cd apps/mobile
pnpm android
```

**Troubleshooting Android**:
```bash
# Clean build
cd android
./gradlew clean
cd ..

# Clear cache
rm -rf node_modules
rm -rf android/app/build
pnpm install

# Rebuild
pnpm android
```

---

### 8. Run Tests

```bash
# From root directory

# Run all tests
pnpm test

# Run tests with coverage
pnpm test:coverage

# Watch mode (for development)
pnpm test:watch

# Backend tests only
cd apps/backend
pnpm test

# Mobile tests only
cd apps/mobile
pnpm test

# E2E tests (requires app running)
cd apps/mobile
pnpm test:e2e:ios
pnpm test:e2e:android
```

---

### 9. Code Quality Tools

```bash
# Linting
pnpm lint

# Fix linting issues
pnpm lint:fix

# Type checking
pnpm typecheck

# Format code
pnpm format

# Pre-commit hook (runs automatically)
# Configured via Husky
```

---

## 🔧 Development Workflow

### Daily workflow:

```bash
# 1. Start local services
docker-compose up -d

# 2. Start backend
cd apps/backend
pnpm dev

# 3. Start mobile app (new terminal)
cd apps/mobile
pnpm start
pnpm ios  # or pnpm android

# 4. Make changes, tests auto-run

# 5. Before committing
pnpm lint
pnpm typecheck
pnpm test

# 6. Commit (Husky runs pre-commit checks)
git add .
git commit -m "feat: add new feature"
```

---

## 🔑 API Keys Setup Guide

### 1. Alchemy (Blockchain RPC)

1. Go to [https://www.alchemy.com/](https://www.alchemy.com/)
2. Sign up for free account
3. Create new app:
   - Chain: Arbitrum
   - Network: Arbitrum Mainnet
4. Copy API key to `.env.local`

**Free tier**: 300M compute units/month (plenty for development)

---

### 2. Turnkey (Key Management)

1. Go to [https://www.turnkey.com/](https://www.turnkey.com/)
2. Sign up (contact sales for developer access)
3. Create organization
4. Generate API keys
5. Copy to `.env.local`

**Note**: Turnkey is in beta, alternative is Magic.link for development

---

### 3. Circle (Fiat On/Off Ramp)

1. Go to [https://developers.circle.com/](https://developers.circle.com/)
2. Sign up for sandbox account
3. Create API key
4. Get wallet ID from dashboard
5. Copy to `.env.local`

**Sandbox mode**: Test with fake cards

---

### 4. Stripe (Payments)

1. Go to [https://stripe.com/](https://stripe.com/)
2. Sign up for free account
3. Get test API keys (Dashboard → Developers → API keys)
4. Copy to `.env.local`

**Test mode**: Use test cards (4242 4242 4242 4242)

---

### 5. Persona (KYC)

1. Go to [https://withpersona.com/](https://withpersona.com/)
2. Sign up for sandbox account
3. Create inquiry template
4. Get API key and template ID
5. Copy to `.env.local`

**Sandbox mode**: Test with fake IDs

---

### 6. Plaid (Bank Linking)

1. Go to [https://plaid.com/](https://plaid.com/)
2. Sign up for free account
3. Get sandbox API keys
4. Copy to `.env.local`

**Sandbox mode**: Use test credentials

---

## 🐛 Common Issues & Solutions

### Issue: "Module not found"
```bash
# Solution: Clear cache and reinstall
rm -rf node_modules
rm pnpm-lock.yaml
pnpm install
```

### Issue: "Port 3000 already in use"
```bash
# Solution: Kill process
lsof -ti:3000 | xargs kill -9

# Or use different port
PORT=3001 pnpm dev
```

### Issue: "Database connection failed"
```bash
# Solution: Check Docker is running
docker-compose ps

# Restart services
docker-compose down
docker-compose up -d
```

### Issue: iOS build failed
```bash
# Solution: Clean and rebuild
cd apps/mobile/ios
rm -rf build
pod deintegrate
pod install
cd ..
pnpm ios
```

### Issue: Android emulator slow
```bash
# Solution: Use x86_64 emulator with hardware acceleration
# In Android Studio:
# Tools → AVD Manager → Create Virtual Device
# Select device with "Play Store" (x86_64)
# Enable Graphics: Hardware - GLES 2.0
```

---

## 🎯 Next Steps

After setup is complete:

1. ✅ **Verify setup**: Run `pnpm test` - all tests should pass
2. 📖 **Read docs**: Review `ROADMAP.md` and `TASKS.md`
3. 🎨 **Check designs**: Review `UX_DESIGN.md`
4. 💻 **Pick a task**: Start with `TASKS.md` → Phase 1
5. 🧪 **Write tests first**: TDD approach
6. 🚀 **Build feature**: Follow architecture in `ARCHITECTURE.md`

---

## 📚 Helpful Resources

### Documentation
- [React Native Docs](https://reactnative.dev/)
- [Fastify Docs](https://www.fastify.io/)
- [Prisma Docs](https://www.prisma.io/docs)
- [viem Docs](https://viem.sh/)
- [Turnkey Docs](https://docs.turnkey.com/)

### Tutorials
- [React Native Tutorial](https://reactnative.dev/docs/tutorial)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Web3 Development](https://ethereum.org/en/developers/)

### Tools
- [Prisma Studio](https://www.prisma.io/studio) - Database GUI
- [Postman](https://www.postman.com/) - API testing
- [Flipper](https://fbflipper.com/) - React Native debugging
- [React Native Debugger](https://github.com/jhen0409/react-native-debugger)

---

## 👥 Getting Help

- **Documentation**: Check `/docs` folder first
- **Issues**: Create GitHub issue with full error log
- **Slack**: Join team Slack (link from PM)
- **Pair Programming**: Schedule with team lead

---

Happy coding! 🎉
