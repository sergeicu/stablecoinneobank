# UX/UI Design Specification - Stablecoin Bank

## 🎯 Design Philosophy

**Target User**: Mainstream consumers who've never used crypto
**Inspiration**: Cash App + Venmo + Apple Pay (NOT MetaMask or Coinbase Wallet)

### Core Principles

1. **No Crypto Jargon**
   - ❌ "Wallet", "Gas", "Transaction hash", "Blockchain"
   - ✅ "Account", "Fee", "Receipt", "Payment"

2. **Progressive Disclosure**
   - Show only what's needed, when it's needed
   - Advanced features hidden until user is ready

3. **Instant Feedback**
   - Every action gets immediate visual response
   - Loading states are animated, not boring spinners

4. **Forgiving UX**
   - Undo send (if not confirmed)
   - Clear error messages with solutions
   - Confirmations for destructive actions

5. **Emotional Design**
   - Success feels rewarding (confetti, checkmarks)
   - Errors are friendly, not scary
   - Micro-interactions delight

---

## 🎨 Visual Design System

### Color Palette

**Primary Colors**:
```css
--primary-blue: #0066FF;      /* Trust, banking */
--primary-dark: #0047B3;      /* Hover states */
--primary-light: #E6F0FF;     /* Backgrounds */

--success-green: #00C853;     /* Positive actions */
--success-light: #E6F9EE;     /* Success backgrounds */

--danger-red: #FF3B30;        /* Warnings, errors */
--danger-light: #FFE6E6;      /* Error backgrounds */

--warning-yellow: #FFB800;    /* Caution */
--warning-light: #FFF8E6;     /* Warning backgrounds */
```

**Neutral Colors**:
```css
--white: #FFFFFF;
--gray-50: #F9FAFB;           /* Page backgrounds */
--gray-100: #F3F4F6;          /* Card backgrounds */
--gray-300: #D1D5DB;          /* Borders */
--gray-500: #6B7280;          /* Secondary text */
--gray-700: #374151;          /* Body text */
--gray-900: #111827;          /* Headings */
--black: #000000;
```

**Dark Mode** (Phase 2):
```css
--dm-background: #000000;
--dm-surface: #1C1C1E;
--dm-text: #FFFFFF;
--dm-text-secondary: #8E8E93;
```

### Typography

**Font Family**: **Inter** (modern, readable, excellent at all sizes)

**Scale**:
```css
--font-display: 32px / 38px (bold)      /* Onboarding headlines */
--font-h1: 24px / 32px (semibold)       /* Screen titles */
--font-h2: 20px / 28px (semibold)       /* Section headers */
--font-body: 16px / 24px (regular)      /* Body text */
--font-body-bold: 16px / 24px (semibold)/* Emphasized text */
--font-caption: 14px / 20px (regular)   /* Captions, metadata */
--font-small: 12px / 16px (regular)     /* Fine print */

/* Special: Balance Display */
--font-balance: 40px / 48px (bold)      /* Large numbers */
--font-balance-sm: 28px / 36px (bold)   /* Smaller balances */
```

**Weight**:
- Regular: 400
- Semibold: 600
- Bold: 700

### Spacing System (8px grid)

```css
--space-1: 4px;    /* Tight spacing */
--space-2: 8px;    /* Default spacing */
--space-3: 16px;   /* Medium spacing */
--space-4: 24px;   /* Section spacing */
--space-5: 32px;   /* Large gaps */
--space-6: 48px;   /* Extra large */
--space-7: 64px;   /* Hero sections */
```

### Border Radius

```css
--radius-sm: 8px;   /* Buttons, inputs */
--radius-md: 12px;  /* Cards */
--radius-lg: 16px;  /* Modals */
--radius-xl: 24px;  /* Bottom sheets */
--radius-full: 999px; /* Pills, avatars */
```

### Shadows

```css
--shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
--shadow-md: 0 4px 6px rgba(0, 0, 0, 0.07);
--shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
--shadow-xl: 0 20px 25px rgba(0, 0, 0, 0.15);
```

---

## 📱 Screen-by-Screen UX Spec

### 1. Splash Screen (0.5 seconds)

**Purpose**: Brand introduction while app loads

**Layout**:
```
┌─────────────────────┐
│                     │
│                     │
│       [LOGO]        │  ← App icon + name
│                     │
│    Stablecoin Bank  │  ← Wordmark
│                     │
│                     │
│    Loading...       │  ← Minimal progress
│                     │
└─────────────────────┘
```

**Animation**:
- Logo fades in (200ms)
- Subtle pulse (1s)
- Fade to onboarding (300ms)

---

### 2. Onboarding Carousel (First Launch)

**Purpose**: Explain value proposition in 3 screens

**Screen 1: "Your Bank, Your Keys"**
```
┌─────────────────────┐
│                     │
│   [Illustration:    │
│    Lock + Phone]    │  ← Hero image
│                     │
│  Your Bank,         │
│  Your Keys          │  ← Headline (display font)
│                     │
│  True ownership.    │
│  No middlemen.      │  ← Subhead (body font)
│                     │
│                     │
│  ●  ○  ○           │  ← Pagination dots
│                     │
│  [   Get Started   ]│  ← Primary button
│                     │
└─────────────────────┘
```

**Screen 2: "Send Money Instantly"**
```
┌─────────────────────┐
│                     │
│   [Illustration:    │
│    Money flying]    │
│                     │
│  Send Money         │
│  Instantly          │
│                     │
│  Fast, cheap        │
│  payments anywhere  │
│                     │
│  ○  ●  ○           │
│                     │
│  [     Next     ]   │
│                     │
└─────────────────────┘
```

**Screen 3: "Backed by Stablecoins"**
```
┌─────────────────────┐
│                     │
│   [Illustration:    │
│    Shield + $]      │
│                     │
│  Backed by          │
│  Real Dollars       │
│                     │
│  USDC: always worth │
│  $1. Always stable. │
│                     │
│  ○  ○  ●           │
│                     │
│  [  Get Started  ]  │  ← Primary button
│                     │
│  [ I have account ] │  ← Text link (small)
└─────────────────────┘
```

**Interaction**:
- Swipe left/right to navigate
- Auto-advance after 3s (optional)
- Skip button (top right)

---

### 3. Passkey Setup

**Purpose**: Create secure account with biometrics

**Layout**:
```
┌─────────────────────┐
│ ←                   │  ← Back button
│                     │
│   [Fingerprint      │
│    Icon - Large]    │  ← Icon (animated)
│                     │
│  Secure Your        │
│  Account            │  ← H1
│                     │
│  Use your fingerprint│
│  or face to keep    │
│  your money safe.   │  ← Body text
│                     │
│                     │
│                     │
│  [   Continue   ]   │  ← Primary button
│                     │
│  Why is this safe?  │  ← Help link (small)
└─────────────────────┘
```

**Flow**:
1. Tap "Continue"
2. System biometric prompt (native iOS/Android)
3. On success → Generate wallet
4. Show loading (3-5s)
5. Success animation → Home

**Loading State**:
```
┌─────────────────────┐
│                     │
│   [Spinner]         │  ← Animated spinner
│                     │
│  Creating your      │
│  account...         │  ← Body text
│                     │
│  This takes a few   │
│  seconds            │  ← Reassurance
└─────────────────────┘
```

**Success State**:
```
┌─────────────────────┐
│                     │
│   [Checkmark ✓]     │  ← Animated checkmark
│                     │
│  You're all set!    │  ← H1
│                     │
│  Your account is    │
│  ready to use       │
│                     │
│  [Auto-dismiss in 2s]
└─────────────────────┘
```

---

### 4. Home Screen (Primary Interface)

**Purpose**: Central hub for all actions

**Layout (Empty State - First Time)**:
```
┌─────────────────────┐
│  9:41        [☰]    │  ← Status bar + menu
│                     │
│  Good morning,      │  ← Personalized greeting
│  Alex 👋            │
│                     │
├─────────────────────┤
│                     │
│      $0.00          │  ← Balance (huge, bold)
│      0.00 USDC      │  ← Crypto amount (small, gray)
│                     │
│  [Illustration:     │
│   Empty wallet]     │  ← Empty state visual
│                     │
│  Get started by     │
│  adding money       │  ← Help text
│                     │
│  [  Add Money  ]    │  ← Primary CTA (green)
│                     │
├─────────────────────┤
│                     │
│  No transactions yet│  ← Empty transaction list
│                     │
└─────────────────────┘
```

**Layout (With Balance)**:
```
┌─────────────────────┐
│  9:41     [Bell] [☰]│  ← Notifications + menu
│                     │
│  Good morning,      │
│  Alex 👋            │
│                     │
├─────────────────────┤  Card (elevated, rounded)
│  ┌─────────────────┐│
│  │   $1,234.56     ││  ← USD balance (primary)
│  │   1,234.56 USDC ││  ← Crypto amount (secondary)
│  │                 ││
│  │  [Send] [Receive││  ← Action buttons
│  │        [Add Money││
│  └─────────────────┘│
├─────────────────────┤
│                     │
│  Recent Activity    │  ← Section header
│                     │
│  ┌─────────────────┐│
│  │ ↑ John Doe      ││  ← Sent (red arrow up)
│  │ -$50.00         ││  ← Amount (negative)
│  │ 2m ago          ││  ← Timestamp (relative)
│  └─────────────────┘│
│  ┌─────────────────┐│
│  │ ↓ Sarah Smith   ││  ← Received (green arrow down)
│  │ +$100.00        ││  ← Amount (positive, green)
│  │ 1h ago          ││
│  └─────────────────┘│
│  ┌─────────────────┐│
│  │ 💳 Added Money  ││
│  │ +$200.00        ││
│  │ Yesterday       ││
│  └─────────────────┘│
│                     │
│  [See All]          │  ← Link to full history
│                     │
└─────────────────────┘
```

**Action Buttons**:
- **Send**: Blue, "↑" icon
- **Receive**: Blue, "↓" icon
- **Add Money**: Green, "+" icon

**Interactions**:
- Pull down to refresh balance
- Tap balance to toggle USD ↔ USDC
- Swipe transaction left for details/share

---

### 5. Send Money Flow

**Step 1: Enter Recipient**
```
┌─────────────────────┐
│ ← Send Money        │  ← Title + back
│                     │
│  To                 │  ← Label
│  ┌─────────────────┐│
│  │ 0x123...        ││  ← Address input
│  │           [📋] ││  ← Paste button
│  └─────────────────┘│
│                     │
│  [Recent]           │  ← Tab selector
│  ┌─────────────────┐│
│  │ 👤 John Doe     ││  ← Contact (if exists)
│  │ Last sent: $50  ││
│  └─────────────────┘│
│  ┌─────────────────┐│
│  │ 👤 Sarah Smith  ││
│  │ Last sent: $20  ││
│  └─────────────────┘│
│                     │
│  [Scan QR Code]     │  ← Secondary button
│                     │
└─────────────────────┘
```

**Validation**:
- Show checkmark ✓ when valid address
- Show ✗ when invalid
- Disable "Next" if invalid

**Step 2: Enter Amount**
```
┌─────────────────────┐
│ ← Send to John      │  ← Contextual title
│                     │
│  Available:         │
│  $1,234.56          │  ← Balance (gray, small)
│                     │
│      $100           │  ← Amount input (huge)
│                     │
│  [USD] [USDC]       │  ← Toggle (segmented control)
│                     │
│  ┌───┬───┬───┐      │
│  │ 1 │ 2 │ 3 │      │  ← Numeric keypad
│  ├───┼───┼───┤      │
│  │ 4 │ 5 │ 6 │      │
│  ├───┼───┼───┤      │
│  │ 7 │ 8 │ 9 │      │
│  ├───┼───┼───┤      │
│  │ . │ 0 │ ⌫ │      │  ← Decimal, zero, delete
│  └───┴───┴───┘      │
│                     │
│  [   Continue   ]   │  ← Primary button (enabled when >0)
│                     │
│  [Max]              │  ← Send all (text button)
└─────────────────────┘
```

**Features**:
- Real-time USD ↔ USDC conversion
- "Max" button sends entire balance
- Disable if amount > balance

**Step 3: Review & Confirm**
```
┌─────────────────────┐
│ ← Review            │
│                     │
│  Sending to         │
│                     │
│  👤 John Doe        │  ← Recipient (large)
│  0x1234...5678      │  ← Address (truncated, small)
│                     │
│  ─────────────────  │
│                     │
│  Amount             │
│  $100.00            │  ← Amount (bold)
│  100.00 USDC        │  ← Crypto amount
│                     │
│  Fee                │
│  $0.05              │  ← Gas fee
│  ~0.05 USDC         │  ← (estimated)
│                     │
│  ─────────────────  │
│                     │
│  Total              │
│  $100.05            │  ← Total (bold, large)
│                     │
│  [Confirm & Send]   │  ← Primary button (green)
│                     │
│  Tap to use Touch ID│  ← Hint (small, gray)
└─────────────────────┘
```

**On Tap "Confirm"**:
1. Biometric prompt (system)
2. If approved → Show sending state
3. If denied → Show error, stay on screen

**Step 4: Sending State**
```
┌─────────────────────┐
│                     │
│                     │
│   [Animated         │
│    Progress]        │  ← Lottie animation (money flying)
│                     │
│  Sending...         │  ← Status text
│                     │
│  This usually takes │
│  a few seconds      │  ← Reassurance
│                     │
│                     │
│  [Cancel]           │  ← Cancel button (if not yet broadcast)
└─────────────────────┘
```

**Step 5: Success State**
```
┌─────────────────────┐
│                     │
│   ✓                 │  ← Big checkmark (animated)
│                     │
│  Sent!              │  ← H1
│                     │
│  $100.00 to John    │  ← Summary
│                     │
│  ─────────────────  │
│                     │
│  Receipt            │
│  Amount: $100.00    │
│  Fee: $0.05         │
│  Total: $100.05     │
│  Jan 15, 2025       │
│  10:34 AM           │
│                     │
│  [View Details]     │  ← Link to transaction
│  [Done]             │  ← Primary button → Home
│  [Share Receipt]    │  ← Secondary button
└─────────────────────┘
```

**Success Animation**:
- Confetti burst (1s)
- Checkmark animates in
- Success sound (optional, gentle)

---

### 6. Receive Money

**Layout**:
```
┌─────────────────────┐
│ ← Receive           │
│                     │
│  Share your address │
│  to receive money   │  ← Instructions
│                     │
│  ┌─────────────────┐│
│  │                 ││
│  │   [QR Code]     ││  ← Large QR code
│  │                 ││
│  └─────────────────┘│
│                     │
│  0x1234567890ABCDEF ││  ← Full address
│  1234567890ABCDEF   ││  ← (wrapped, monospace)
│                     │
│  [Copy Address]     │  ← Primary button
│  [Share]            │  ← Secondary button
│                     │
│  ⚠️ Only send USDC  │  ← Warning (small, yellow bg)
│  on Arbitrum        │
└─────────────────────┘
```

**Interactions**:
- **Copy**: Shows toast "Address copied!"
- **Share**: System share sheet (text or QR image)
- **Request Amount** (future): Link to payment request

---

### 7. Transaction History

**Layout**:
```
┌─────────────────────┐
│ ← Activity          │
│                     │
│  [Search]           │  ← Search bar (Phase 2)
│  [All ▾] [Filter]   │  ← Dropdown + filter (Phase 2)
│                     │
│  Today              │  ← Date separator
│  ┌─────────────────┐│
│  │ ↑ John Doe      ││
│  │ -$50.00         ││
│  │ 2:34 PM         ││
│  │ ⏱️ Pending      ││  ← Status badge (yellow)
│  └─────────────────┘│
│  ┌─────────────────┐│
│  │ ↓ Sarah Smith   ││
│  │ +$100.00        ││
│  │ 10:15 AM        ││
│  │ ✓ Confirmed     ││  ← Status badge (green)
│  └─────────────────┘│
│                     │
│  Yesterday          │
│  ┌─────────────────┐│
│  │ 💳 Added Money  ││
│  │ +$200.00        ││
│  │ 3:45 PM         ││
│  │ ✓ Confirmed     ││
│  └─────────────────┘│
│                     │
│  Jan 13             │
│  [Load More...]     │
└─────────────────────┘
```

**Interactions**:
- Tap transaction → Detail modal
- Pull to refresh
- Infinite scroll (load 20 at a time)
- Swipe left → Quick actions (share, details)

**Transaction Detail Modal**:
```
┌─────────────────────┐
│ ← Transaction       │  ← Bottom sheet (slides up)
│                     │
│  ↓ Received         │  ← Type (green)
│                     │
│  +$100.00           │  ← Amount (large, green)
│  +100.00 USDC       │  ← Crypto amount
│                     │
│  ─────────────────  │
│                     │
│  From               │
│  Sarah Smith        │  ← Contact (if saved)
│  0x1234...5678      │  ← Address
│                     │
│  Date               │
│  Jan 14, 2025       │
│  10:15 AM           │
│                     │
│  Status             │
│  ✓ Confirmed        │  ← Badge
│                     │
│  Fee                │
│  $0.00              │  ← (no fee for receiving)
│                     │
│  ─────────────────  │
│                     │
│  [View on Explorer] │  ← Link (opens browser)
│  [Share Receipt]    │  ← Button
│  [Add to Contacts]  │  ← Button (if not saved)
│                     │
└─────────────────────┘
```

---

### 8. Add Money (Fiat On-Ramp)

**Step 1: KYC Check**
```
┌─────────────────────┐
│ ← Add Money         │
│                     │
│  To add money, we   │
│  need to verify     │
│  your identity.     │  ← Explanation
│                     │
│  This is required   │
│  by law to prevent  │
│  fraud.             │  ← Reassurance
│                     │
│  [Illustration:     │
│   ID card]          │  ← Visual
│                     │
│  It takes 2 minutes │  ← Time estimate
│                     │
│  [Verify Identity]  │  ← Primary button
│                     │
│  Why is this needed?│  ← Help link
└─────────────────────┘
```

**If KYC approved, skip to Step 2**

**Step 2: Select Amount**
```
┌─────────────────────┐
│ ← Add Money         │
│                     │
│  How much?          │  ← Label
│                     │
│  ┌───┬───┬───┐      │
│  │$50│$100$200│     │  ← Quick amounts (chips)
│  └───┴───┴───┘      │
│  ┌───┬───┐          │
│  │$500$1000│        │
│  └───┴───┘          │
│                     │
│  Or enter custom:   │
│                     │
│      $100           │  ← Custom input (large)
│                     │
│  You'll receive     │
│  ~99.71 USDC        │  ← Estimated USDC (gray)
│                     │
│  Fee: $2.99 (3%)    │  ← Fee breakdown
│                     │
│  [Continue]         │  ← Primary button
└─────────────────────┘
```

**Step 3: Payment Method**
```
┌─────────────────────┐
│ ← Payment           │
│                     │
│  Credit or Debit    │  ← Label
│                     │
│  ┌─────────────────┐│
│  │ 💳 Visa ****1234││  ← Saved card (if exists)
│  │ [Edit] [Delete] ││
│  └─────────────────┘│
│                     │
│  [Add New Card]     │  ← Button
│                     │
│  ─────────────────  │
│                     │
│  Bank Account       │
│  (3-5 days)         │  ← ACH option (Phase 2)
│                     │
│  [Link Bank]        │  ← Button (Plaid)
│                     │
│  [Continue]         │
└─────────────────────┘
```

**If "Add New Card"**:
```
┌─────────────────────┐
│ ← Add Card          │
│                     │
│  Card Number        │
│  ┌─────────────────┐│
│  │ 1234 5678 9012  ││  ← Stripe Element
│  └─────────────────┘│
│                     │
│  Expiry      CVV    │
│  ┌────┐    ┌────┐  │
│  │12/25│   │123 │  │
│  └────┘    └────┘  │
│                     │
│  Name on Card       │
│  ┌─────────────────┐│
│  │ Alex Johnson    ││
│  └─────────────────┘│
│                     │
│  [Save Card]        │  ← Checkbox
│                     │
│  [Add]              │  ← Primary button
│                     │
│  🔒 Secured by      │
│  Stripe             │  ← Trust badge
└─────────────────────┘
```

**Step 4: Review & Confirm**
```
┌─────────────────────┐
│ ← Review            │
│                     │
│  Adding             │
│  $100.00            │  ← Amount (large)
│                     │
│  ─────────────────  │
│                     │
│  Payment Method     │
│  💳 Visa ****1234   │
│                     │
│  Fee                │
│  $2.99              │
│                     │
│  You'll Receive     │
│  ~99.71 USDC        │  ← Estimated (bold)
│                     │
│  ─────────────────  │
│                     │
│  Total Charged      │
│  $102.99            │  ← Total (large, bold)
│                     │
│  [Confirm]          │  ← Primary button (green)
│                     │
│  Funds arrive in    │
│  ~5 minutes         │  ← Estimate
└─────────────────────┘
```

**Step 5: Processing**
```
┌─────────────────────┐
│                     │
│   [Animated         │
│    Progress]        │  ← Lottie (loading)
│                     │
│  Processing...      │
│                     │
│  This usually takes │
│  a few minutes      │
│                     │
└─────────────────────┘
```

**Step 6: Success**
```
┌─────────────────────┐
│                     │
│   ✓                 │  ← Checkmark
│                     │
│  Money Added!       │
│                     │
│  99.71 USDC         │  ← Amount
│  ($100.00)          │
│                     │
│  Your new balance:  │
│  $1,334.27          │  ← Updated balance
│                     │
│  [Done]             │  ← Primary button → Home
│  [Add More]         │  ← Secondary button
└─────────────────────┘
```

---

### 9. Settings Screen

**Layout**:
```
┌─────────────────────┐
│ ← Settings          │
│                     │
│  👤 Alex Johnson    │  ← Profile section
│  alex@email.com     │
│  [Edit Profile]     │
│                     │
│  ─────────────────  │
│                     │
│  Account            │  ← Section header
│  [KYC Status]       │  → ✓ Verified (green badge)
│  [Transaction Limits│
│  [Linked Banks]     │
│                     │
│  Security           │
│  [Touch ID]         │  → Toggle (ON)
│  [Transaction PIN]  │  → Toggle (OFF)
│  [Backup & Recovery]│  → Not set (warning)
│                     │
│  Preferences        │
│  [Currency]         │  → USD
│  [Language]         │  → English
│  [Notifications]    │  → All enabled
│                     │
│  Support            │
│  [Help Center]      │
│  [Contact Support]  │
│  [Report a Problem] │
│                     │
│  Legal              │
│  [Terms of Service] │
│  [Privacy Policy]   │
│  [Licenses]         │
│                     │
│  [Logout]           │  ← Destructive button (red)
│                     │
│  Version 1.0.0      │  ← App version (small, gray)
└─────────────────────┘
```

---

## 🎨 Components Library

### Buttons

**Primary Button**:
```css
background: var(--primary-blue);
color: white;
height: 52px;
border-radius: 12px;
font: var(--font-body-bold);
shadow: var(--shadow-sm);

/* Hover/Press */
background: var(--primary-dark);
shadow: var(--shadow-md);
transform: scale(0.98);
```

**Secondary Button**:
```css
background: var(--gray-100);
color: var(--gray-900);
height: 52px;
border-radius: 12px;
font: var(--font-body-bold);

/* Hover */
background: var(--gray-300);
```

**Destructive Button**:
```css
background: var(--danger-red);
color: white;
/* Same sizing as primary */
```

**Text Button**:
```css
background: transparent;
color: var(--primary-blue);
font: var(--font-body-bold);
/* No border, no shadow */
```

### Inputs

**Text Input**:
```css
background: var(--gray-100);
border: 1px solid var(--gray-300);
border-radius: 12px;
height: 52px;
padding: 0 16px;
font: var(--font-body);

/* Focus */
border-color: var(--primary-blue);
box-shadow: 0 0 0 3px var(--primary-light);

/* Error */
border-color: var(--danger-red);
box-shadow: 0 0 0 3px var(--danger-light);
```

**Amount Input** (Large, centered):
```css
background: transparent;
border: none;
font: var(--font-balance);
text-align: center;
```

### Cards

**Elevated Card**:
```css
background: white;
border-radius: 16px;
padding: 24px;
shadow: var(--shadow-lg);
```

**List Item Card**:
```css
background: white;
border-radius: 12px;
padding: 16px;
shadow: var(--shadow-sm);
margin-bottom: 8px;

/* Press */
background: var(--gray-50);
```

### Status Badges

**Pending**:
```css
background: var(--warning-light);
color: var(--warning-yellow);
padding: 4px 12px;
border-radius: 999px;
font: var(--font-small);
font-weight: 600;
```

**Confirmed**:
```css
background: var(--success-light);
color: var(--success-green);
/* Same sizing */
```

**Failed**:
```css
background: var(--danger-light);
color: var(--danger-red);
/* Same sizing */
```

---

## 🎭 Animations & Micro-Interactions

### Loading States

**Skeleton Loaders**:
- Balance card: Shimmer effect
- Transaction list: Gray boxes that pulse
- No boring spinners unless necessary

**Progress Indicators**:
- Linear progress bar (thin, top of screen)
- Circular spinner (only for modals)
- Lottie animations for key flows (send, receive, add money)

### Success Animations

**Checkmark**:
- Circle draws in (400ms)
- Checkmark animates from bottom-left (200ms)
- Brief scale pulse (100ms)

**Confetti**:
- Burst from center (1s duration)
- Only for high-value actions (first transaction, large amount)

### Transitions

**Screen Transitions**:
- Push/Pop: Slide from right (iOS style)
- Modal: Slide up from bottom (300ms ease-out)
- Fade: For overlays (200ms)

**Gestures**:
- Swipe left: Quick actions (transaction detail, delete)
- Swipe right: Back navigation
- Pull down: Refresh
- Long press: Contextual menu

---

## ♿ Accessibility

### VoiceOver/TalkBack Support

- All interactive elements labeled
- Proper heading hierarchy
- Screen reader announcements for actions
- Alternative text for icons/images

### High Contrast Mode

- Increase border weights
- More saturated colors
- No reliance on color alone for status

### Touch Targets

- Minimum 44x44pt (iOS), 48x48dp (Android)
- Adequate spacing between buttons
- No tiny tap areas

### Font Scaling

- Support dynamic type (iOS)
- Support font scaling (Android)
- Test at 200% scale
- No clipped text

---

## 🌍 Localization

### Currencies

- Display user's local currency (USD, EUR, GBP, etc.)
- Real-time conversion rates
- Format per locale (€100,00 vs $100.00)

### Languages (Phase 4)

- English (default)
- Spanish
- French
- German
- Mandarin

### Date/Time

- Locale-aware formatting
- Relative timestamps ("2m ago", "Yesterday")
- Full format in details (Jan 14, 2025, 10:15 AM)

---

## 📏 Design Deliverables Checklist

For Figma handoff:

- [ ] All screens designed (see list above)
- [ ] Light mode (Dark mode Phase 2)
- [ ] Mobile: iOS + Android variants
- [ ] Tablet layouts (future)
- [ ] Loading states
- [ ] Error states
- [ ] Empty states
- [ ] Success states
- [ ] Edge cases (long names, large numbers, etc.)
- [ ] Interactive prototype
- [ ] Component library in Figma
- [ ] Design tokens (JSON export)
- [ ] Icon set (SVG)
- [ ] Illustrations (SVG)
- [ ] Animations (Lottie JSON)
- [ ] Style guide document

---

## 🎯 UX Success Metrics

### Onboarding
- **Completion rate**: >80%
- **Time to first transaction**: <5 minutes
- **Drop-off point**: Identify and fix

### Core Flows
- **Send success rate**: >95%
- **Receive QR scan success**: >90%
- **Fiat on-ramp completion**: >70%

### Engagement
- **Daily active users**: Track growth
- **Avg. transactions/user/week**: >3
- **Return rate (Day 7)**: >40%

### Satisfaction
- **NPS (Net Promoter Score)**: >40
- **App Store rating**: >4.5 stars
- **Support tickets/user**: <0.1

---

**Design Reference**:
- Cash App (simple, friendly)
- Venmo (social, approachable)
- Apple Pay (minimal, trustworthy)
- Revolut (banking features, clean)

**Anti-Patterns to Avoid**:
- MetaMask (too technical)
- Coinbase Wallet (confusing for normies)
- Traditional crypto UIs (hex addresses everywhere, jargon)

---

This spec ensures the app is **dead simple** for mainstream users while maintaining security and non-custodial principles. Every screen has been designed to minimize cognitive load and maximize trust.
