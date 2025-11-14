# Technology Stack - Stablecoin Bank

## Overview
Non-custodial stablecoin bank with iOS/Android apps, emphasizing mainstream UX and traditional banking features.

---

## 🎯 Core Principles
- **Non-custodial**: Users control their keys
- **Mainstream UX**: No crypto jargon, bank-like interface
- **TDD**: 80%+ test coverage
- **Multi-chain**: Start Arbitrum, expand to Ethereum, Polygon, Base
- **Compliance-ready**: KYC for fiat rails, anonymous for pure crypto

---

## 📱 Mobile Applications

### Framework: **React Native**
**Rationale**:
- 90% code sharing between iOS/Android
- Fast iteration, single codebase
- Excellent crypto library support
- Performance sufficient for financial apps

**Key Libraries**:
```json
{
  "core": [
    "@react-navigation/native",      // Navigation
    "react-native-reanimated",       // Smooth animations
    "react-native-gesture-handler",  // Touch interactions
    "@shopify/flash-list",           // Performant lists
    "react-native-mmkv",             // Fast local storage
    "zustand"                        // State management (simpler than Redux)
  ],
  "crypto": [
    "viem",                          // Modern web3 library
    "@turnkey/sdk-react-native",     // Passkey infrastructure
    "ethers",                        // Backup web3 lib
    "@noble/secp256k1",              // Crypto primitives
    "bip39"                          // Seed phrase generation
  ],
  "security": [
    "react-native-keychain",         // Secure storage
    "react-native-biometrics",       // FaceID/TouchID
    "@react-native-passkey/passkey", // Passkey support
    "react-native-encrypted-storage" // Encrypted local data
  ],
  "ui": [
    "tamagui",                       // Performant UI kit
    "react-native-svg",              // Icons, graphs
    "react-native-vision-camera",    // QR scanning
    "react-native-chart-kit"         // Transaction charts
  ],
  "testing": [
    "jest",                          // Unit tests
    "react-native-testing-library",  // Component tests
    "detox",                         // E2E tests
    "@testing-library/react-hooks"   // Hook testing
  ]
}
```

### Alternative: **Native Apps** (if React Native underperforms)
- iOS: Swift + SwiftUI
- Android: Kotlin + Jetpack Compose
- More work, but maximum performance

---

## 🔧 Backend Services

### Primary Language: **TypeScript (Node.js)**
**Rationale**:
- Seamless web3 integration
- Shared types with mobile app
- Rich ecosystem for crypto tooling
- Fast development

### Framework: **Fastify**
**Rationale**:
- 2x faster than Express
- TypeScript-first
- Built-in validation (JSON Schema)
- Excellent plugin ecosystem

### Architecture: **Microservices (Monorepo)**
```
services/
├── api-gateway/          # Public API, rate limiting, auth
├── wallet-service/       # Wallet creation, key management
├── transaction-service/  # Send/receive, history, indexing
├── fiat-service/         # On/off ramps, banking integrations
├── notification-service/ # Push, email, SMS
├── compliance-service/   # KYC/AML checks
└── analytics-service/    # User metrics, fraud detection
```

**Monorepo Tool**: **Turborepo** or **Nx**

### Key Backend Libraries:
```json
{
  "framework": "fastify",
  "web3": [
    "viem",                    // Blockchain interactions
    "@arbitrum/sdk",           // Arbitrum-specific tools
    "@ethersproject/providers" // Multi-provider support
  ],
  "database": [
    "prisma",                  // ORM with excellent TypeScript support
    "@prisma/client",
    "ioredis"                  // Redis client
  ],
  "auth": [
    "@turnkey/sdk-server",     // Passkey backend
    "jsonwebtoken",            // JWT tokens
    "bcrypt"                   // Password hashing (if needed)
  ],
  "payment": [
    "stripe",                  // Fiat payments
    "@circle-fin/circle-sdk",  // USDC on/off ramps
    "plaid"                    // Bank account linking
  ],
  "queues": [
    "bullmq",                  // Job queues (Redis-based)
    "@sentry/node"             // Error tracking
  ],
  "validation": [
    "zod",                     // Runtime validation + TypeScript types
    "ajv"                      // JSON Schema validation
  ],
  "testing": [
    "vitest",                  // Fast test runner
    "supertest",               // HTTP testing
    "testcontainers",          // Docker containers for tests
    "@faker-js/faker"          // Test data generation
  ]
}
```

---

## 🗄️ Database Layer

### Primary Database: **PostgreSQL 15+**
**Schema**:
```sql
-- Core tables
users               # User accounts, KYC status
wallets             # User wallets (multi-chain)
transactions        # Transaction history (indexed)
contacts            # Address book
fiat_accounts       # Linked bank accounts
fiat_transactions   # On/off ramp history
recovery_guardians  # Social recovery contacts
session_logs        # Audit trail
```

**Rationale**:
- ACID compliance (critical for financial data)
- JSON support (flexible schemas)
- Excellent indexing
- Proven at scale

### Caching: **Redis 7+**
**Use Cases**:
- Session storage
- Rate limiting
- Transaction mempool
- Gas price cache
- Real-time balance cache

### Time-Series: **TimescaleDB** (PostgreSQL extension)
**Use Cases**:
- Transaction analytics
- Price history
- Gas fee tracking
- User behavior metrics

---

## ⛓️ Blockchain Infrastructure

### Primary Network: **Arbitrum One**
- Low fees (~$0.01-0.10)
- Fast finality (~0.3s)
- Ethereum security
- Native USDC support

### Multi-Chain Support (Phase 3):
- **Ethereum Mainnet** - L1 security, high fees
- **Polygon PoS** - Ultra-low fees
- **Base** - Coinbase L2, growing ecosystem
- **Optimism** - Alternative optimistic rollup

### RPC Providers: **Redundant Multi-Provider**
```typescript
// Priority fallback
1. Alchemy (primary)
2. Infura (backup)
3. Quicknode (backup)
4. Public RPC (last resort)
```

### Blockchain Indexing: **The Graph** or **Ponder**
**Rationale**:
- Fast transaction history queries
- Event-driven architecture
- GraphQL API
- Reduced RPC calls

### Gas Optimization:
- **ERC-4337 Account Abstraction** (Phase 2)
  - Gasless transactions (sponsor gas)
  - Batch transactions
  - Social recovery built-in

---

## 🔐 Authentication & Key Management

### Solution: **Turnkey** or **Privy**

#### Option A: **Turnkey** (Recommended)
**Pros**:
- Passkey-native (WebAuthn)
- MPC key management
- No single point of failure
- Open-source friendly
- Excellent developer experience

**Cons**:
- Newer, smaller ecosystem
- Self-hosted infrastructure more complex

#### Option B: **Privy**
**Pros**:
- Embedded wallets
- Social login (Google, Apple)
- Email recovery
- Managed infrastructure

**Cons**:
- More custodial (keys held by Privy)
- Less control

### **Recommendation**: **Turnkey for true non-custodial**

### Key Architecture:
```
User Device (Biometric)
    ↓ Passkey
Turnkey API (MPC)
    ↓ Signs transactions
Blockchain
```

### Backup Strategy:
1. **Primary**: Passkey synced via iCloud/Google
2. **Secondary**: Social recovery (3-of-5 guardians)
3. **Tertiary**: Encrypted seed phrase export (optional, power users)

---

## 💰 Fiat On/Off Ramp

### Primary: **Circle** (USDC native)
**Capabilities**:
- Buy USDC with debit/credit card
- Sell USDC to bank account (ACH)
- Direct USDC minting/redemption
- KYC built-in
- Compliance-ready

### Secondary: **Stripe**
**Capabilities**:
- Credit card processing
- ACH transfers
- International payments
- Excellent UX

### Tertiary: **Plaid**
**Capabilities**:
- Bank account linking
- Balance verification
- ACH initiation
- Identity verification

### KYC/AML: **Persona** or **Sumsub**
- Identity verification
- Document scanning
- Liveness checks
- Risk scoring

---

## 🧪 Testing Strategy (TDD)

### Test Pyramid:
```
         E2E Tests (10%)           ← Detox (Mobile), Playwright (Web)
    ↗                     ↖
  Integration Tests (30%)          ← Supertest, Testcontainers
 ↗                         ↖
Unit Tests (60%)                   ← Vitest, Jest, React Testing Library
```

### Coverage Requirements:
- **Unit Tests**: 80%+ coverage
- **Integration Tests**: All API endpoints
- **E2E Tests**: Critical user flows
  - Wallet creation
  - Send/receive
  - Fiat on-ramp
  - Recovery flow

### Testing Tools:
```yaml
Mobile:
  - Jest: Unit tests
  - React Testing Library: Component tests
  - Detox: E2E tests on simulators

Backend:
  - Vitest: Unit/integration tests
  - Supertest: API testing
  - Testcontainers: Database/Redis in Docker

Smart Contracts:
  - Hardhat: Contract tests
  - Foundry: Fuzzing, gas optimization
```

### CI/CD Pipeline:
```yaml
# .github/workflows/test.yml
1. Lint (ESLint, Prettier)
2. Type check (TypeScript)
3. Unit tests (parallel)
4. Integration tests (with test DB)
5. E2E tests (on merge to main)
6. Build mobile apps
7. Deploy to staging
```

---

## 🏗️ Infrastructure

### Hosting: **AWS** (recommended) or **Railway** (simpler)

#### AWS Architecture:
```
┌─── CloudFront (CDN)
│
├─── ECS/Fargate (Backend services)
│    ├─── API Gateway
│    ├─── Wallet Service
│    ├─── Transaction Service
│    └─── Fiat Service
│
├─── RDS (PostgreSQL)
│    └─── Read replicas
│
├─── ElastiCache (Redis)
│
├─── S3 (Backups, documents)
│
└─── SQS (Message queues)
```

#### Railway (Simpler Alternative):
- One-click PostgreSQL + Redis
- Auto-deploy from Git
- Simple pricing
- Good for MVP

### CDN: **Cloudflare**
- DDoS protection
- Global edge network
- Free tier generous

### Monitoring:
- **Sentry**: Error tracking
- **Datadog** or **Grafana**: Metrics, logs
- **Mixpanel**: User analytics

---

## 🎨 Design System

### UI Framework: **Tamagui**
**Rationale**:
- React Native + Web support
- Excellent performance
- Built-in dark mode
- Themed components

### Design Tokens:
```typescript
// Mainstream, friendly banking aesthetic
const theme = {
  colors: {
    primary: '#0066FF',      // Trust, banking blue
    success: '#00C853',      // Green for positive actions
    danger: '#FF3B30',       // Red for warnings
    background: '#FFFFFF',   // Clean white
    surface: '#F5F5F7',      // Light gray
  },
  typography: {
    family: 'Inter',         // Modern, readable
    sizes: {
      display: 32,
      h1: 24,
      h2: 20,
      body: 16,
      caption: 14,
    }
  },
  spacing: [0, 4, 8, 16, 24, 32, 48, 64],
  radius: [0, 4, 8, 16, 24],
}
```

### Accessibility:
- WCAG 2.1 AA compliance
- VoiceOver/TalkBack support
- Minimum touch targets: 44x44pt
- High contrast mode

---

## 📊 Analytics & Monitoring

### User Analytics: **Mixpanel** or **Amplitude**
- User flows
- Feature adoption
- Retention metrics
- A/B testing

### Blockchain Analytics:
- Transaction success/failure rates
- Average gas costs
- Network latency
- Smart contract interactions

### Security Monitoring:
- Failed login attempts
- Unusual transaction patterns
- KYC fraud detection
- API abuse detection

---

## 🔒 Security Measures

### Application Security:
- **Certificate Pinning** (mobile apps)
- **Code Obfuscation** (React Native Hermes)
- **Jailbreak/Root Detection**
- **Secure Enclave** for key storage (iOS)
- **Hardware-backed Keystore** (Android)

### Backend Security:
- **Rate Limiting** (by IP, by user)
- **Input Validation** (Zod schemas)
- **SQL Injection Prevention** (Prisma ORM)
- **CORS** properly configured
- **Helmet.js** for headers
- **Regular dependency audits**

### Smart Contract Security:
- **Audited contracts only**
- **Multi-sig for admin functions**
- **Timelock for upgrades**
- **Bug bounty program**

---

## 🌍 Compliance & Legal

### KYC Levels:
1. **Anonymous** (crypto-to-crypto only)
   - Up to $1,000 balance
   - No fiat access

2. **Basic KYC** (name, DOB, address)
   - Up to $10,000 balance
   - Basic fiat on-ramp

3. **Full KYC** (ID verification, selfie)
   - Unlimited balance
   - Full fiat on/off-ramp
   - Bank account linking

### AML Monitoring:
- Transaction screening (OFAC, sanctions lists)
- Suspicious activity reporting (SAR)
- Travel Rule compliance (if >$1,000)

### Data Privacy:
- **GDPR compliant** (EU users)
- **CCPA compliant** (California users)
- **Data encryption at rest** (AES-256)
- **Data encryption in transit** (TLS 1.3)

---

## 📦 Development Tools

### Package Management:
- **pnpm** (faster, more efficient than npm/yarn)

### Code Quality:
```json
{
  "linting": "ESLint + TypeScript ESLint",
  "formatting": "Prettier",
  "pre-commit": "Husky + lint-staged",
  "commit-messages": "Commitlint (conventional commits)"
}
```

### Documentation:
- **Docusaurus** for public docs
- **Storybook** for component library
- **OpenAPI/Swagger** for API docs
- **TypeDoc** for code documentation

### Version Control:
- **Git** with conventional commits
- **Semantic versioning**
- **Changesets** for release management

---

## 🚀 Deployment Strategy

### Mobile Apps:
- **iOS**: TestFlight → App Store
- **Android**: Internal testing → Beta → Production
- **OTA Updates**: Expo Updates or CodePush (minor updates)

### Backend:
- **Blue/Green Deployments** (zero downtime)
- **Canary Releases** (gradual rollout)
- **Feature Flags** (LaunchDarkly or Flagsmith)
- **Rollback Plan** (automated on error spike)

### Database Migrations:
- **Prisma Migrate** (development)
- **Manual review** for production migrations
- **Backward compatible** migrations only

---

## 💻 Developer Experience

### Local Development:
```bash
# One command to rule them all
pnpm install
pnpm dev

# Spins up:
# - PostgreSQL (Docker)
# - Redis (Docker)
# - Backend services
# - Mobile app (Expo)
# - Local blockchain (Hardhat node)
```

### Environment Management:
```
.env.local          # Local development
.env.staging        # Staging environment
.env.production     # Production (secrets in Vault)
```

### Secrets Management:
- **Development**: .env files (gitignored)
- **Production**: AWS Secrets Manager or HashiCorp Vault

---

## 📈 Scalability Plan

### Phase 1 (MVP): 1,000 users
- Single region
- Minimal infrastructure
- Can run on Railway

### Phase 2: 10,000 users
- Multi-region (US, EU)
- Redis cluster
- Read replicas

### Phase 3: 100,000+ users
- Global CDN
- Database sharding
- Microservices on Kubernetes
- Message queues for async processing

---

## 💰 Cost Estimation (Monthly)

### MVP (1,000 users):
```
Infrastructure:
  Railway/AWS:        $200
  Database:           $100
  Redis:              $50

Services:
  Turnkey:            $100
  Circle:             Pay-per-transaction
  Alchemy RPC:        $100 (free tier may suffice)
  Sentry:             $0 (free tier)

Total: ~$550/month
```

### Scale (10,000 users):
```
Infrastructure:      $2,000
Services:            $1,500
Total: ~$3,500/month
```

---

## 🎯 Success Metrics

### Technical KPIs:
- **Uptime**: 99.9%+
- **API Latency**: p95 < 200ms
- **Transaction Confirmation**: < 30s
- **App Crash Rate**: < 0.1%
- **Test Coverage**: 80%+

### Product KPIs:
- **Onboarding Completion**: 80%+
- **First Transaction**: Within 5 minutes
- **Daily Active Users**: Track growth
- **Transaction Success Rate**: 99%+
- **User Retention** (Day 7): 40%+

---

## 📚 Tech Stack Summary

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Mobile** | React Native | Code sharing, fast iteration |
| **Backend** | Node.js/TypeScript + Fastify | Web3 ecosystem, type safety |
| **Database** | PostgreSQL + Redis | ACID + caching |
| **Blockchain** | Arbitrum (+ multi-chain) | Low fees, fast, secure |
| **Web3** | viem | Modern, TypeScript-first |
| **Auth** | Turnkey + Biometrics | True non-custodial, great UX |
| **Fiat** | Circle + Stripe | USDC native + payments |
| **KYC** | Persona | Easy integration |
| **Testing** | Vitest + Jest + Detox | Comprehensive coverage |
| **Hosting** | AWS or Railway | Scalable or simple |
| **Monitoring** | Sentry + Datadog | Errors + metrics |

---

**Next Steps**: See `ROADMAP.md` for development phases and `TASKS.md` for parallel execution plan.
