# 🏦 Stablecoin Bank - Non-Custodial Digital Banking

**Your bank, your keys. Banking made simple.**

A non-custodial stablecoin bank with iOS and Android apps, designed for mainstream users. Think Cash App meets crypto, with true ownership.

---

## 🎯 Vision

Build a digital bank where:
- **You own your money** - Non-custodial, you control your keys
- **It just works** - No crypto jargon, simple as Venmo
- **Global & instant** - Send money anywhere, confirm in seconds
- **Stable value** - Backed by USDC, always worth $1
- **Traditional banking** - Fiat on/off-ramps, cards, analytics

---

## ✨ Key Features

### Phase 1 - Core Wallet (MVP)
- ✅ **Simple onboarding** - Passkey + biometric, no complex seed phrases
- ✅ **Send & receive** - Instant USDC transfers on Arbitrum
- ✅ **Transaction history** - Track all your payments
- ✅ **Fiat on-ramp** - Buy USDC with debit/credit card
- ✅ **Bank-like UX** - No crypto jargon, mainstream design

### Phase 2 - Banking Features
- 💳 **Fiat off-ramp** - Cash out to your bank account
- 📇 **Contacts** - Save addresses, send to friends easily
- 📷 **QR payments** - Scan to pay, tap to receive
- 🔄 **Account recovery** - Social recovery with trusted contacts
- 🔔 **Notifications** - Real-time push for all transactions

### Phase 3 - Multi-Chain & Advanced
- ⛓️ **Multi-chain** - Ethereum, Polygon, Base support
- 💰 **Savings & yield** - Earn interest on USDC
- 💳 **Virtual debit card** - Spend crypto anywhere
- 📊 **Analytics** - Budget tracking, spending insights

### Phase 4 - DeFi & Ecosystem
- 🤖 **Gasless transactions** - We pay the fees
- 🏪 **Merchant tools** - Accept payments, invoices, APIs
- 🌐 **Web app** - Desktop version
- 🌍 **International** - Multi-currency, localized

---

## 📚 Documentation

Comprehensive docs for this project:

| Document | Description |
|----------|-------------|
| **[TECH_STACK.md](docs/TECH_STACK.md)** | Complete technology stack, libraries, tools, and rationale |
| **[ROADMAP.md](docs/ROADMAP.md)** | 4-phase development plan with timeline (24-32 weeks) |
| **[TASKS.md](docs/TASKS.md)** | Detailed task breakdown for parallel execution |
| **[UX_DESIGN.md](docs/UX_DESIGN.md)** | Screen-by-screen UX specification, design system |
| **[ARCHITECTURE.md](docs/ARCHITECTURE.md)** | System architecture, database schema, API design |

---

## 🛠️ Tech Stack Summary

### Mobile
- **Framework**: React Native (iOS + Android, 90% code sharing)
- **UI**: Tamagui (performant, themed components)
- **State**: Zustand (simple, fast)
- **Web3**: viem + Turnkey SDK
- **Testing**: Jest, Detox E2E

### Backend
- **Language**: TypeScript (Node.js)
- **Framework**: Fastify (2x faster than Express)
- **Architecture**: Microservices (monorepo)
- **Database**: PostgreSQL + Redis + TimescaleDB
- **Web3**: viem, Alchemy RPC

### Blockchain
- **Primary**: Arbitrum (low fees, fast)
- **Multi-chain**: Ethereum, Polygon, Base (Phase 3)
- **Stablecoin**: USDC (Circle native)
- **Indexing**: The Graph or Ponder

### Key Services
- **Auth & Keys**: Turnkey (passkeys, MPC wallets)
- **Fiat**: Circle (on/off-ramp), Stripe (payments)
- **KYC**: Persona (identity verification)
- **Banking**: Plaid (bank linking)

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- pnpm 8+
- Docker (for local dev)
- iOS: Xcode 15+, macOS
- Android: Android Studio

### Installation

```bash
# Clone repo
git clone https://github.com/yourorg/stablecoinneobank.git
cd stablecoinneobank

# Install dependencies
pnpm install

# Setup environment
cp .env.example .env.local
# Fill in API keys (Alchemy, Turnkey, Circle, etc.)

# Start local dev environment (Postgres, Redis)
docker-compose up -d

# Run database migrations
pnpm db:migrate

# Start backend
pnpm dev:backend

# Start mobile app (in another terminal)
pnpm dev:mobile
```

### Environment Variables

```bash
# .env.local
NODE_ENV=development

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/stablecoin_bank
REDIS_URL=redis://localhost:6379

# Blockchain
ALCHEMY_API_KEY=your_alchemy_key
ARBITRUM_RPC_URL=https://arb-mainnet.g.alchemy.com/v2/YOUR_KEY

# Turnkey (Auth & Key Management)
TURNKEY_API_PUBLIC_KEY=your_public_key
TURNKEY_API_PRIVATE_KEY=your_private_key
TURNKEY_ORG_ID=your_org_id

# Circle (Fiat)
CIRCLE_API_KEY=your_circle_key
CIRCLE_MASTER_WALLET_ID=your_wallet_id

# Stripe (Payments)
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...

# Persona (KYC)
PERSONA_API_KEY=your_persona_key
PERSONA_TEMPLATE_ID=your_template_id

# Plaid (Bank Linking)
PLAID_CLIENT_ID=your_client_id
PLAID_SECRET=your_secret

# JWT
JWT_SECRET=your_random_secret_here

# Monitoring
SENTRY_DSN=your_sentry_dsn
```

---

## 📱 Mobile App Development

```bash
# iOS
cd apps/mobile
pnpm ios

# Android
pnpm android

# Run tests
pnpm test

# E2E tests
pnpm test:e2e

# Lint
pnpm lint

# Type check
pnpm typecheck
```

---

## 🧪 Testing

### Run all tests
```bash
pnpm test
```

### Test coverage
```bash
pnpm test:coverage

# Target: 80%+ coverage
```

### E2E tests
```bash
# Mobile (Detox)
pnpm test:e2e:ios
pnpm test:e2e:android

# Backend (Supertest)
pnpm test:integration
```

---

## 📊 Project Structure

```
stablecoinneobank/
├── apps/
│   ├── mobile/              # React Native app
│   │   ├── src/
│   │   │   ├── components/  # UI components
│   │   │   ├── screens/     # App screens
│   │   │   ├── navigation/  # Navigation config
│   │   │   ├── services/    # API services
│   │   │   └── store/       # State management
│   │   ├── ios/             # iOS native
│   │   ├── android/         # Android native
│   │   └── package.json
│   └── backend/             # Backend services
│       ├── services/
│       │   ├── api-gateway/
│       │   ├── wallet-service/
│       │   ├── transaction-service/
│       │   └── fiat-service/
│       └── package.json
├── packages/
│   ├── ui/                  # Shared UI components
│   ├── types/               # Shared TypeScript types
│   ├── contracts/           # Smart contract ABIs
│   └── utils/               # Shared utilities
├── docs/                    # Documentation
│   ├── TECH_STACK.md
│   ├── ROADMAP.md
│   ├── TASKS.md
│   ├── UX_DESIGN.md
│   └── ARCHITECTURE.md
├── docker-compose.yml       # Local dev environment
├── package.json             # Root package.json
├── pnpm-workspace.yaml      # Monorepo config
└── README.md                # This file
```

---

## 🎯 Development Phases

### Phase 1: Core Wallet (6-8 weeks) ← **START HERE**
**Goal**: MVP with send/receive, fiat on-ramp

**Team**: 6-8 people
- 2 Mobile Engineers
- 2 Backend Engineers
- 1 Blockchain Engineer
- 1 QA Engineer
- 1 Designer
- 1 Product Manager

**Deliverables**:
- iOS + Android app (TestFlight/Beta)
- Send/receive USDC on Arbitrum
- Buy USDC with card
- Transaction history
- 80%+ test coverage

**Success Metrics**:
- Onboarding completion: 80%+
- First transaction: <5 minutes
- App crash rate: <0.5%

---

### Phase 2: Banking Features (6-8 weeks)
**Goal**: Traditional banking UX

**New Features**:
- Fiat off-ramp (cash out)
- Contacts & address book
- QR code scanning
- Social recovery
- Push notifications

---

### Phase 3: Multi-Chain & Advanced (6-8 weeks)
**Goal**: Expand capabilities

**New Features**:
- Multi-chain (Ethereum, Polygon, Base)
- Savings with yield (Aave/Compound)
- Virtual debit card
- Spending analytics

---

### Phase 4: DeFi & Ecosystem (6-8 weeks)
**Goal**: Scale and expand

**New Features**:
- Gasless transactions (ERC-4337)
- Merchant tools & APIs
- Web application
- International expansion

---

## 🔒 Security

### Key Management
- **Turnkey**: Non-custodial MPC wallets
- **Passkeys**: WebAuthn (biometric auth)
- **Social Recovery**: 3-of-5 trusted guardians
- **No seed phrases**: For daily use (optional for power users)

### Data Security
- **Encryption at rest**: AES-256 (PostgreSQL)
- **Encryption in transit**: TLS 1.3
- **Secure storage**: iOS Keychain, Android Keystore
- **No logs**: Sensitive data never logged

### Compliance
- **KYC/AML**: Persona integration, tiered limits
- **GDPR/CCPA**: Compliant data handling
- **Audits**: Regular security audits
- **Bug bounty**: Planned (Phase 2)

---

## 🌍 Roadmap to Launch

| Milestone | Timeline | Status |
|-----------|----------|--------|
| **Phase 1 Alpha** | Week 8 | 🔵 Planned |
| **Phase 1 Beta** | Week 16 | 🔵 Planned |
| **Public Beta** | Week 24 | 🔵 Planned |
| **Full Launch** | Week 32 | 🔵 Planned |

**Total**: 6-8 months to production

---

## 📈 Success Metrics

### Technical KPIs
- Uptime: 99.9%+
- API Latency (p95): <200ms
- Transaction confirm: <30s
- App crash rate: <0.1%
- Test coverage: 80%+

### Product KPIs
- Onboarding completion: 80%+
- First transaction: <5 minutes
- Day 7 retention: 40%+
- NPS: 40+
- App Store rating: 4.5+ stars

---

## 🤝 Contributing

We're not open source yet, but will be in the future!

### Development Workflow
1. Create feature branch: `git checkout -b feature/my-feature`
2. Write tests first (TDD)
3. Implement feature
4. Ensure tests pass: `pnpm test`
5. Lint & type check: `pnpm lint && pnpm typecheck`
6. Create PR with description
7. Wait for review & CI to pass
8. Merge!

### Commit Convention
```
feat: add QR code scanning
fix: resolve transaction pending state bug
docs: update API documentation
test: add tests for balance service
refactor: simplify wallet creation flow
```

---

## 📄 License

TBD (likely MIT or Apache 2.0)

---

## 🙏 Acknowledgments

Built with:
- React Native
- Fastify
- PostgreSQL
- Turnkey
- Circle
- Arbitrum

Inspired by:
- Cash App (UX simplicity)
- Argent Wallet (social recovery)
- Coinbase (trust & compliance)

---

## 📞 Contact

- **Website**: TBD
- **Email**: TBD
- **Twitter**: TBD
- **Discord**: TBD

---

## 🚀 Let's Build!

This is a comprehensive plan for a production-ready, non-custodial stablecoin bank.

**Next steps**:
1. Review all documentation
2. Set up development environment
3. Start Phase 1 (Core Wallet)
4. Ship MVP in 6-8 weeks
5. Iterate based on user feedback

Ready to revolutionize banking? Let's go! 💪

---

**Built with ❤️ for mainstream crypto adoption**
