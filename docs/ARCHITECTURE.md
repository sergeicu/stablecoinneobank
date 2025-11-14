# System Architecture - Stablecoin Bank

## 🏗️ High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        MOBILE APPS                          │
│                                                             │
│  ┌──────────────┐              ┌──────────────┐           │
│  │   iOS App    │              │  Android App │           │
│  │ (React Native│              │ (React Native│           │
│  │  or Swift)   │              │  or Kotlin)  │           │
│  └──────┬───────┘              └──────┬───────┘           │
│         │                              │                   │
│         └──────────────┬───────────────┘                   │
│                        │                                   │
└────────────────────────┼───────────────────────────────────┘
                         │
                         │ HTTPS (TLS 1.3)
                         │
┌────────────────────────▼───────────────────────────────────┐
│                    API GATEWAY                              │
│  - Rate Limiting                                           │
│  - Authentication (JWT)                                    │
│  - Request Routing                                         │
│  - Load Balancing                                          │
└────────────────────────┬───────────────────────────────────┘
                         │
         ┌───────────────┼───────────────┐
         │               │               │
         ▼               ▼               ▼
┌─────────────┐  ┌──────────────┐  ┌──────────────┐
│   Wallet    │  │ Transaction  │  │    Fiat      │
│   Service   │  │   Service    │  │   Service    │
└──────┬──────┘  └──────┬───────┘  └──────┬───────┘
       │                │                  │
       └────────────────┼──────────────────┘
                        │
         ┌──────────────┼──────────────┐
         │              │              │
         ▼              ▼              ▼
┌─────────────┐  ┌──────────┐  ┌──────────────┐
│ PostgreSQL  │  │  Redis   │  │  TimescaleDB │
│  (Primary)  │  │ (Cache)  │  │  (Analytics) │
└─────────────┘  └──────────┘  └──────────────┘

         │
         ▼
┌─────────────────────────────────────────────────┐
│              EXTERNAL SERVICES                  │
│                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐     │
│  │ Turnkey  │  │  Circle  │  │  Stripe  │     │
│  │ (Keys)   │  │ (Fiat)   │  │(Payment) │     │
│  └──────────┘  └──────────┘  └──────────┘     │
│                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐     │
│  │  Alchemy │  │ Persona  │  │  Plaid   │     │
│  │  (RPC)   │  │  (KYC)   │  │ (Bank)   │     │
│  └──────────┘  └──────────┘  └──────────┘     │
└─────────────────────────────────────────────────┘

         │
         ▼
┌─────────────────────────────────────────────────┐
│              BLOCKCHAIN LAYER                    │
│                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │ Arbitrum │  │ Ethereum │  │ Polygon  │      │
│  │   One    │  │ Mainnet  │  │   PoS    │      │
│  └──────────┘  └──────────┘  └──────────┘      │
│                                                  │
│        USDC Smart Contracts                     │
└──────────────────────────────────────────────────┘
```

---

## 📱 Mobile Application Architecture

### Tech Stack
- **Framework**: React Native 0.73+
- **Navigation**: React Navigation v6
- **State Management**: Zustand (simple, performant)
- **Local Storage**: MMKV (encrypted, fast)
- **API Client**: Axios + React Query
- **UI Library**: Tamagui
- **Web3**: viem + Turnkey SDK

### Folder Structure

```
apps/mobile/
├── src/
│   ├── components/         # Reusable UI components
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   ├── Card.tsx
│   │   └── ...
│   ├── screens/            # Screen components
│   │   ├── auth/
│   │   │   ├── OnboardingScreen.tsx
│   │   │   └── PasskeySetupScreen.tsx
│   │   ├── home/
│   │   │   └── HomeScreen.tsx
│   │   ├── send/
│   │   │   ├── SendScreen.tsx
│   │   │   ├── RecipientInput.tsx
│   │   │   └── AmountInput.tsx
│   │   └── ...
│   ├── navigation/         # Navigation config
│   │   ├── RootNavigator.tsx
│   │   └── AuthNavigator.tsx
│   ├── store/              # Zustand stores
│   │   ├── useAuthStore.ts
│   │   ├── useWalletStore.ts
│   │   └── useTransactionStore.ts
│   ├── services/           # API services
│   │   ├── api.ts
│   │   ├── wallet.ts
│   │   ├── transactions.ts
│   │   └── fiat.ts
│   ├── hooks/              # Custom hooks
│   │   ├── useBalance.ts
│   │   ├── useBiometric.ts
│   │   └── useTransactions.ts
│   ├── utils/              # Utility functions
│   │   ├── format.ts       # Currency, date formatting
│   │   ├── validation.ts   # Address validation
│   │   └── crypto.ts       # Crypto helpers
│   ├── types/              # TypeScript types
│   │   └── index.ts
│   ├── constants/          # App constants
│   │   ├── colors.ts
│   │   └── config.ts
│   └── App.tsx             # Root component
├── ios/                    # iOS native code
├── android/                # Android native code
├── __tests__/              # Tests
│   ├── components/
│   ├── screens/
│   └── e2e/
└── package.json
```

### Key Design Patterns

#### 1. Component Architecture
```typescript
// Atomic Design Pattern
components/
  ├── atoms/       // Button, Input, Text
  ├── molecules/   // FormField, TransactionItem
  ├── organisms/   // TransactionList, BalanceCard
  └── templates/   // ScreenLayout
```

#### 2. State Management (Zustand)
```typescript
// useWalletStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';
import { MMKV } from 'react-native-mmkv';

const storage = new MMKV();

interface WalletState {
  address: string | null;
  balance: string;
  usdBalance: string;
  setAddress: (address: string) => void;
  updateBalance: (balance: string, usdBalance: string) => void;
  clearWallet: () => void;
}

export const useWalletStore = create<WalletState>()(
  persist(
    (set) => ({
      address: null,
      balance: '0',
      usdBalance: '0.00',
      setAddress: (address) => set({ address }),
      updateBalance: (balance, usdBalance) =>
        set({ balance, usdBalance }),
      clearWallet: () =>
        set({ address: null, balance: '0', usdBalance: '0.00' }),
    }),
    {
      name: 'wallet-storage',
      storage: {
        getItem: (name) => storage.getString(name) ?? null,
        setItem: (name, value) => storage.set(name, value),
        removeItem: (name) => storage.delete(name),
      },
    }
  )
);
```

#### 3. API Service Layer
```typescript
// services/api.ts
import axios from 'axios';
import { useAuthStore } from '../store/useAuthStore';

const api = axios.create({
  baseURL: process.env.API_URL,
  timeout: 10000,
});

// Request interceptor (add auth token)
api.interceptors.request.use((config) => {
  const token = useAuthStore.getState().token;
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Response interceptor (handle errors)
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      useAuthStore.getState().logout();
    }
    return Promise.reject(error);
  }
);

export default api;
```

#### 4. Custom Hooks
```typescript
// hooks/useBalance.ts
import { useQuery } from '@tanstack/react-query';
import { getBalance } from '../services/wallet';
import { useWalletStore } from '../store/useWalletStore';

export const useBalance = () => {
  const address = useWalletStore((state) => state.address);
  const updateBalance = useWalletStore((state) => state.updateBalance);

  return useQuery({
    queryKey: ['balance', address],
    queryFn: async () => {
      const data = await getBalance(address!);
      updateBalance(data.usdc, data.usd);
      return data;
    },
    enabled: !!address,
    refetchInterval: 10000, // Poll every 10s
    staleTime: 5000,
  });
};
```

---

## 🔧 Backend Services Architecture

### Microservices Overview

#### 1. API Gateway
**Responsibilities**:
- Authentication & authorization
- Rate limiting (by IP, by user)
- Request routing
- Load balancing
- API versioning

**Tech**:
- Fastify
- JWT validation
- Redis (rate limiting)

**Endpoints**:
```
GET  /health              → Health check
POST /api/v1/auth/*       → Wallet service
GET  /api/v1/wallet/*     → Wallet service
POST /api/v1/transaction/*→ Transaction service
GET  /api/v1/fiat/*       → Fiat service
```

#### 2. Wallet Service
**Responsibilities**:
- User registration
- Wallet creation (via Turnkey)
- Wallet management
- Balance queries

**Database Tables**:
```sql
users (
  id UUID PRIMARY KEY,
  created_at TIMESTAMP,
  email TEXT,
  kyc_status ENUM('none', 'pending', 'approved', 'rejected'),
  kyc_tier INT DEFAULT 0,
  turnkey_user_id TEXT UNIQUE
)

wallets (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  address TEXT UNIQUE NOT NULL,
  chain TEXT NOT NULL,
  public_key TEXT NOT NULL,
  turnkey_wallet_id TEXT NOT NULL,
  created_at TIMESTAMP
)
```

**API**:
```typescript
POST /api/v1/wallet/create
  Body: { turnkeyUserId: string }
  Response: { address: string, publicKey: string }

GET /api/v1/wallet/:address/balance
  Response: { usdc: string, usd: string, updatedAt: number }
```

#### 3. Transaction Service
**Responsibilities**:
- Transaction creation
- Transaction signing (via Turnkey)
- Transaction broadcasting
- Transaction tracking
- History queries

**Database Tables**:
```sql
transactions (
  id UUID PRIMARY KEY,
  hash TEXT UNIQUE NOT NULL,
  user_id UUID REFERENCES users(id),
  from_address TEXT NOT NULL,
  to_address TEXT NOT NULL,
  amount DECIMAL(36, 18) NOT NULL,
  fee DECIMAL(36, 18),
  chain TEXT NOT NULL,
  status TEXT NOT NULL,
  created_at TIMESTAMP,
  confirmed_at TIMESTAMP,
  block_number BIGINT,
  error_message TEXT
)

CREATE INDEX idx_transactions_user ON transactions(user_id);
CREATE INDEX idx_transactions_hash ON transactions(hash);
CREATE INDEX idx_transactions_status ON transactions(status);
```

**API**:
```typescript
POST /api/v1/transaction/send
  Body: {
    from: string,
    to: string,
    amount: string,
    chain: string
  }
  Response: { txHash: string, status: 'pending' }

GET /api/v1/transaction/:hash
  Response: Transaction

GET /api/v1/transactions?address={addr}&page={n}
  Response: { transactions: Transaction[], hasMore: boolean }
```

**Transaction Flow**:
```typescript
async function sendTransaction(req: SendTxRequest): Promise<SendTxResponse> {
  // 1. Validate inputs
  validateAddress(req.to);
  validateAmount(req.amount);

  // 2. Check balance
  const balance = await getBalance(req.from);
  if (balance < req.amount) {
    throw new InsufficientFundsError();
  }

  // 3. Estimate gas
  const gasEstimate = await estimateGas(req);

  // 4. Create unsigned transaction
  const unsignedTx = await createTransaction({
    from: req.from,
    to: req.to,
    value: parseUnits(req.amount, 6), // USDC has 6 decimals
    gas: gasEstimate,
  });

  // 5. Sign via Turnkey
  const signedTx = await turnkey.signTransaction(unsignedTx);

  // 6. Broadcast to network
  const txHash = await provider.sendTransaction(signedTx);

  // 7. Store in database
  await db.transaction.create({
    hash: txHash,
    userId: req.userId,
    fromAddress: req.from,
    toAddress: req.to,
    amount: req.amount,
    fee: gasEstimate.toString(),
    chain: req.chain,
    status: 'pending',
  });

  // 8. Start tracking (background job)
  await queue.add('track-transaction', { txHash });

  return { txHash, status: 'pending' };
}
```

#### 4. Fiat Service
**Responsibilities**:
- Fiat on-ramp (buy crypto)
- Fiat off-ramp (sell crypto)
- KYC integration (Persona)
- Payment processing (Circle, Stripe)
- Bank account linking (Plaid)

**Database Tables**:
```sql
fiat_transactions (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  type TEXT NOT NULL, -- 'onramp' or 'offramp'
  fiat_amount DECIMAL(12, 2),
  fiat_currency TEXT DEFAULT 'USD',
  crypto_amount DECIMAL(36, 18),
  fee DECIMAL(12, 2),
  status TEXT NOT NULL,
  provider TEXT, -- 'circle', 'stripe'
  provider_tx_id TEXT,
  created_at TIMESTAMP,
  completed_at TIMESTAMP
)

bank_accounts (
  id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  plaid_account_id TEXT UNIQUE,
  mask TEXT, -- Last 4 digits
  name TEXT,
  type TEXT, -- 'checking', 'savings'
  created_at TIMESTAMP
)
```

**API**:
```typescript
POST /api/v1/fiat/onramp
  Body: {
    amount: number,
    paymentMethod: 'card' | 'ach',
    cardToken?: string,
    bankAccountId?: string
  }
  Response: { orderId: string, status: string }

POST /api/v1/fiat/offramp
  Body: {
    amount: number,
    bankAccountId: string
  }
  Response: { orderId: string, estimatedDays: number }

POST /api/v1/kyc/initiate
  Response: { sessionId: string, url: string }
```

**Circle Integration**:
```typescript
import { Circle } from '@circle-fin/circle-sdk';

const circle = new Circle({
  apiKey: process.env.CIRCLE_API_KEY,
  environment: 'sandbox', // or 'production'
});

async function buyUSDC(params: {
  userId: string;
  amount: number;
  cardToken: string;
  walletAddress: string;
}): Promise<string> {
  // 1. Create payment
  const payment = await circle.payments.createPayment({
    amount: {
      amount: params.amount.toString(),
      currency: 'USD',
    },
    source: {
      type: 'card',
      id: params.cardToken,
    },
    description: 'Buy USDC',
    idempotencyKey: generateIdempotencyKey(),
  });

  // 2. Transfer USDC to user wallet
  const transfer = await circle.transfers.createTransfer({
    source: {
      type: 'wallet',
      id: process.env.CIRCLE_MASTER_WALLET_ID,
    },
    destination: {
      type: 'blockchain',
      chain: 'ARBI', // Arbitrum
      address: params.walletAddress,
    },
    amount: {
      amount: (params.amount * 0.97).toString(), // Minus 3% fee
      currency: 'USD',
    },
  });

  return transfer.id;
}
```

---

## 🗄️ Database Architecture

### PostgreSQL Schema

#### Core Tables

**users**
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
  email TEXT UNIQUE,
  phone TEXT,
  name TEXT,
  avatar_url TEXT,
  kyc_status TEXT NOT NULL DEFAULT 'none',
  kyc_tier INT NOT NULL DEFAULT 0,
  kyc_provider TEXT,
  kyc_provider_id TEXT,
  turnkey_user_id TEXT UNIQUE NOT NULL,
  preferences JSONB DEFAULT '{}'::jsonb,
  settings JSONB DEFAULT '{}'::jsonb
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_turnkey ON users(turnkey_user_id);
```

**wallets**
```sql
CREATE TABLE wallets (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  address TEXT NOT NULL,
  chain TEXT NOT NULL,
  public_key TEXT NOT NULL,
  turnkey_wallet_id TEXT NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),

  UNIQUE(address, chain)
);

CREATE INDEX idx_wallets_user ON wallets(user_id);
CREATE INDEX idx_wallets_address ON wallets(address);
```

**transactions**
```sql
CREATE TABLE transactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  hash TEXT UNIQUE NOT NULL,
  user_id UUID NOT NULL REFERENCES users(id),
  from_address TEXT NOT NULL,
  to_address TEXT NOT NULL,
  amount DECIMAL(36, 18) NOT NULL,
  fee DECIMAL(36, 18),
  chain TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'pending',
  type TEXT NOT NULL, -- 'send' or 'receive'
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  confirmed_at TIMESTAMP,
  block_number BIGINT,
  error_message TEXT
);

CREATE INDEX idx_transactions_user ON transactions(user_id);
CREATE INDEX idx_transactions_hash ON transactions(hash);
CREATE INDEX idx_transactions_from ON transactions(from_address);
CREATE INDEX idx_transactions_to ON transactions(to_address);
CREATE INDEX idx_transactions_created ON transactions(created_at DESC);
```

**contacts**
```sql
CREATE TABLE contacts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  address TEXT NOT NULL,
  avatar_url TEXT,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),

  UNIQUE(user_id, address)
);

CREATE INDEX idx_contacts_user ON contacts(user_id);
```

#### Performance Optimization

**Partitioning** (for large tables):
```sql
-- Partition transactions by month
CREATE TABLE transactions_2025_01 PARTITION OF transactions
  FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');

CREATE TABLE transactions_2025_02 PARTITION OF transactions
  FOR VALUES FROM ('2025-02-01') TO ('2025-03-01');
```

**Materialized Views** (for analytics):
```sql
CREATE MATERIALIZED VIEW user_stats AS
SELECT
  user_id,
  COUNT(*) AS total_transactions,
  SUM(CASE WHEN type = 'send' THEN amount ELSE 0 END) AS total_sent,
  SUM(CASE WHEN type = 'receive' THEN amount ELSE 0 END) AS total_received,
  MAX(created_at) AS last_transaction_at
FROM transactions
WHERE status = 'confirmed'
GROUP BY user_id;

CREATE UNIQUE INDEX idx_user_stats_user ON user_stats(user_id);

-- Refresh daily
REFRESH MATERIALIZED VIEW CONCURRENTLY user_stats;
```

### Redis Schema

**Key Patterns**:
```
# User sessions
session:{userId} → { token, expiresAt, ... }

# Balance cache (5s TTL)
balance:{address}:{chain} → { usdc, usd, updatedAt }

# Rate limiting
ratelimit:api:{ip}:{endpoint} → count
ratelimit:transaction:{userId} → count

# Transaction status cache
tx:{hash} → { status, confirmations }

# Gas price cache
gas:{chain} → { slow, average, fast }
```

**Example**:
```typescript
import Redis from 'ioredis';

const redis = new Redis(process.env.REDIS_URL);

// Cache balance (5s TTL)
async function cacheBalance(address: string, balance: Balance) {
  const key = `balance:${address}:arbitrum`;
  await redis.setex(key, 5, JSON.stringify(balance));
}

// Rate limit (100 requests per minute)
async function checkRateLimit(userId: string): Promise<boolean> {
  const key = `ratelimit:transaction:${userId}`;
  const current = await redis.incr(key);

  if (current === 1) {
    await redis.expire(key, 60); // 1 minute window
  }

  return current <= 100;
}
```

---

## ⛓️ Blockchain Integration

### Multi-Provider Setup

```typescript
import { createPublicClient, http, fallback } from 'viem';
import { arbitrum } from 'viem/chains';

const providers = [
  http(process.env.ALCHEMY_RPC_URL),
  http(process.env.INFURA_RPC_URL),
  http(process.env.QUICKNODE_RPC_URL),
  http('https://arb1.arbitrum.io/rpc'), // Public fallback
];

export const publicClient = createPublicClient({
  chain: arbitrum,
  transport: fallback(providers, {
    rank: true, // Automatically rank by latency
  }),
});
```

### USDC Contract Interaction

```typescript
import { parseUnits, formatUnits } from 'viem';

const USDC_ADDRESS = '0xaf88d065e77c8cC2239327C5EDb3A432268e5831'; // Arbitrum

const USDC_ABI = [
  {
    name: 'balanceOf',
    type: 'function',
    inputs: [{ name: 'account', type: 'address' }],
    outputs: [{ name: '', type: 'uint256' }],
  },
  {
    name: 'transfer',
    type: 'function',
    inputs: [
      { name: 'to', type: 'address' },
      { name: 'amount', type: 'uint256' },
    ],
    outputs: [{ name: '', type: 'bool' }],
  },
];

// Get USDC balance
async function getUSDCBalance(address: string): Promise<string> {
  const balance = await publicClient.readContract({
    address: USDC_ADDRESS,
    abi: USDC_ABI,
    functionName: 'balanceOf',
    args: [address],
  });

  return formatUnits(balance, 6); // USDC has 6 decimals
}

// Transfer USDC
async function transferUSDC(to: string, amount: string) {
  const amountWei = parseUnits(amount, 6);

  // This would be signed by Turnkey in production
  return publicClient.writeContract({
    address: USDC_ADDRESS,
    abi: USDC_ABI,
    functionName: 'transfer',
    args: [to, amountWei],
  });
}
```

### Transaction Tracking

```typescript
import { Queue, Worker } from 'bullmq';

const transactionQueue = new Queue('transactions', {
  connection: redis,
});

// Add transaction to tracking queue
await transactionQueue.add('track', {
  txHash: '0x123...',
  userId: 'uuid',
});

// Worker to track transaction status
const worker = new Worker(
  'transactions',
  async (job) => {
    const { txHash, userId } = job.data;

    while (true) {
      const receipt = await publicClient.getTransactionReceipt({
        hash: txHash,
      });

      if (receipt) {
        // Transaction confirmed
        await db.transaction.update({
          where: { hash: txHash },
          data: {
            status: receipt.status === 'success' ? 'confirmed' : 'failed',
            confirmedAt: new Date(),
            blockNumber: receipt.blockNumber,
          },
        });

        // Send push notification
        await sendNotification(userId, {
          title: 'Transaction Confirmed',
          body: `Your transaction ${txHash.slice(0, 10)}... is confirmed`,
        });

        break;
      }

      // Wait 5 seconds before checking again
      await new Promise((resolve) => setTimeout(resolve, 5000));
    }
  },
  { connection: redis }
);
```

---

## 🔐 Security Architecture

### Authentication Flow

```typescript
// 1. User creates passkey (mobile)
const passkey = await Passkey.create({
  challenge: serverChallenge,
  user: {
    id: userId,
    name: email,
  },
});

// 2. Register passkey with Turnkey
const turnkeyUser = await turnkey.createUser({
  userName: email,
  authenticators: [passkey],
});

// 3. Login with passkey (biometric)
const assertion = await Passkey.authenticate({
  challenge: serverChallenge,
});

// 4. Verify with Turnkey & issue JWT
const verified = await turnkey.verifyAssertion(assertion);
if (verified) {
  const token = jwt.sign({ userId, turnkeyUserId }, JWT_SECRET, {
    expiresIn: '7d',
  });
  return { token };
}
```

### Key Management (Turnkey)

```typescript
import { Turnkey } from '@turnkey/sdk-server';

const turnkey = new Turnkey({
  apiBaseUrl: 'https://api.turnkey.com',
  apiPublicKey: process.env.TURNKEY_API_PUBLIC_KEY,
  apiPrivateKey: process.env.TURNKEY_API_PRIVATE_KEY,
  defaultOrganizationId: process.env.TURNKEY_ORG_ID,
});

// Create wallet for user
async function createWallet(userId: string) {
  const wallet = await turnkey.createWallet({
    walletName: `user-${userId}`,
    accounts: [
      {
        curve: 'CURVE_SECP256K1',
        pathFormat: 'PATH_FORMAT_BIP32',
        path: "m/44'/60'/0'/0/0", // Ethereum derivation path
      },
    ],
  });

  return {
    walletId: wallet.walletId,
    address: wallet.accounts[0].address,
    publicKey: wallet.accounts[0].publicKey,
  };
}

// Sign transaction
async function signTransaction(walletId: string, tx: UnsignedTransaction) {
  const signed = await turnkey.signTransaction({
    organizationId: process.env.TURNKEY_ORG_ID,
    parameters: {
      signWith: walletId,
      type: 'TRANSACTION_TYPE_ETHEREUM',
      unsignedTransaction: tx,
    },
  });

  return signed.signedTransaction;
}
```

### Data Encryption

**At Rest**:
```sql
-- PostgreSQL: Transparent Data Encryption (TDE)
-- Encrypt sensitive columns
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Store encrypted seed phrases (if backup feature)
INSERT INTO user_backups (user_id, encrypted_seed)
VALUES (
  $1,
  pgp_sym_encrypt($2, current_setting('app.encryption_key'))
);
```

**In Transit**:
- TLS 1.3 for all API calls
- Certificate pinning in mobile app
- No sensitive data in logs

---

## 📊 Monitoring & Observability

### Metrics (Prometheus + Grafana)

```typescript
import { Counter, Histogram } from 'prom-client';

// API request counter
const apiRequests = new Counter({
  name: 'api_requests_total',
  help: 'Total API requests',
  labelNames: ['method', 'endpoint', 'status'],
});

// Transaction latency histogram
const txLatency = new Histogram({
  name: 'transaction_duration_seconds',
  help: 'Transaction processing time',
  buckets: [0.1, 0.5, 1, 2, 5, 10],
});

// Middleware
app.addHook('onResponse', (request, reply, done) => {
  apiRequests.inc({
    method: request.method,
    endpoint: request.routerPath,
    status: reply.statusCode,
  });
  done();
});
```

### Error Tracking (Sentry)

```typescript
import * as Sentry from '@sentry/node';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1,
});

// Capture errors
try {
  await sendTransaction(params);
} catch (error) {
  Sentry.captureException(error, {
    tags: {
      userId: params.userId,
      txType: 'send',
    },
  });
  throw error;
}
```

### Logging (Pino)

```typescript
import pino from 'pino';

const logger = pino({
  level: process.env.LOG_LEVEL || 'info',
  redact: ['req.headers.authorization', 'password', 'seed'],
});

logger.info({ userId, address }, 'Wallet created');
logger.error({ err, txHash }, 'Transaction failed');
```

---

## 🚀 Deployment Architecture

### AWS Setup (Production)

```
┌─────────────────────────────────────────────────┐
│                  CloudFront CDN                 │
│          (Static assets, API caching)           │
└────────────────────┬────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────┐
│              Application Load Balancer          │
│         (SSL termination, health checks)        │
└────────────────────┬────────────────────────────┘
                     │
         ┌───────────┼───────────┐
         │           │           │
         ▼           ▼           ▼
    ┌────────┐  ┌────────┐  ┌────────┐
    │ ECS/   │  │ ECS/   │  │ ECS/   │
    │ Fargate│  │ Fargate│  │ Fargate│
    │ (API)  │  │ (API)  │  │ (API)  │
    └───┬────┘  └───┬────┘  └───┬────┘
        │           │           │
        └───────────┼───────────┘
                    │
         ┌──────────┼──────────┐
         │          │          │
         ▼          ▼          ▼
    ┌────────┐  ┌──────┐  ┌─────────┐
    │   RDS  │  │Redis │  │   SQS   │
    │ (Multi-│  │(Elasti│  │(Message │
    │   AZ)  │  │Cache)│  │ Queue)  │
    └────────┘  └──────┘  └─────────┘
```

**Infrastructure as Code (Terraform)**:
```hcl
# terraform/main.tf
resource "aws_ecs_cluster" "main" {
  name = "stablecoin-bank-cluster"
}

resource "aws_ecs_service" "api" {
  name            = "api-service"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.api.arn
  desired_count   = 3

  load_balancer {
    target_group_arn = aws_lb_target_group.api.arn
    container_name   = "api"
    container_port   = 3000
  }
}

resource "aws_db_instance" "postgres" {
  identifier          = "stablecoin-bank-db"
  engine              = "postgres"
  engine_version      = "15.3"
  instance_class      = "db.t3.medium"
  allocated_storage   = 100
  multi_az            = true
  backup_retention_period = 7
}
```

---

## 🧪 Testing Strategy

### Test Pyramid

```
           ┌─────────┐
           │   E2E   │  10% (Slow, expensive)
         ┌─┴─────────┴─┐
         │ Integration │  30% (Medium)
     ┌───┴─────────────┴───┐
     │       Unit Tests     │  60% (Fast, cheap)
     └─────────────────────┘
```

### Test Examples

**Unit Test**:
```typescript
// __tests__/utils/format.test.ts
import { formatCurrency, formatAddress } from '../../src/utils/format';

describe('formatCurrency', () => {
  it('formats USD correctly', () => {
    expect(formatCurrency(1234.56, 'USD')).toBe('$1,234.56');
  });

  it('handles zero', () => {
    expect(formatCurrency(0, 'USD')).toBe('$0.00');
  });
});

describe('formatAddress', () => {
  it('truncates Ethereum address', () => {
    const address = '0x1234567890abcdef1234567890abcdef12345678';
    expect(formatAddress(address)).toBe('0x1234...5678');
  });
});
```

**Integration Test**:
```typescript
// __tests__/api/wallet.test.ts
import { afterAll, beforeAll, describe, expect, it } from 'vitest';
import { createApp } from '../../src/app';
import { startTestContainers, stopTestContainers } from '../helpers/containers';

describe('Wallet API', () => {
  let app;

  beforeAll(async () => {
    await startTestContainers(); // Start Postgres + Redis
    app = await createApp();
  });

  afterAll(async () => {
    await app.close();
    await stopTestContainers();
  });

  it('creates a wallet', async () => {
    const response = await app.inject({
      method: 'POST',
      url: '/api/v1/wallet/create',
      headers: { authorization: 'Bearer test-token' },
      payload: { turnkeyUserId: 'test-user' },
    });

    expect(response.statusCode).toBe(200);
    expect(response.json()).toHaveProperty('address');
  });
});
```

**E2E Test**:
```typescript
// e2e/send-money.test.ts
import { by, device, element, expect } from 'detox';

describe('Send Money Flow', () => {
  beforeAll(async () => {
    await device.launchApp({ newInstance: true });
  });

  it('sends USDC successfully', async () => {
    // Navigate to Send screen
    await element(by.id('send-button')).tap();

    // Enter recipient
    await element(by.id('recipient-input')).typeText('0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb');

    // Enter amount
    await element(by.id('amount-input')).typeText('10');

    // Continue
    await element(by.id('continue-button')).tap();

    // Confirm (mocked biometric)
    await element(by.id('confirm-button')).tap();

    // Verify success
    await expect(element(by.id('success-message'))).toBeVisible();
  });
});
```

---

This architecture is designed for:
- **Scalability**: Horizontal scaling, load balancing
- **Reliability**: Multi-AZ, redundancy, failover
- **Security**: Non-custodial keys, encryption, monitoring
- **Performance**: Caching, optimized queries, CDN
- **Maintainability**: Microservices, tests, monitoring

Ready to build! 🚀
