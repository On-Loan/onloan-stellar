# 🏦 OnLoan

<div align="center">

![OnLoan Banner](https://img.shields.io/badge/OnLoan-DeFi%20Lending-8B5CF6?style=for-the-badge&logo=stellar&logoColor=white)

**Decentralized Peer-to-Peer Lending & Borrowing on Stellar**

[![Stellar](https://img.shields.io/badge/Built%20on-Stellar-7C3AED?style=flat-square&logo=stellar)](https://stellar.org)
[![Soroban](https://img.shields.io/badge/Smart%20Contracts-Soroban-8B5CF6?style=flat-square)](https://soroban.stellar.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)

[Live Demo](https://onloan.stellar.app) • [Pitch Deck](https://docs.onloan.io/pitch) • [Demo Video](https://youtube.com/onloan-demo) • [Documentation](https://docs.onloan.io)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Problems & Solutions](#-problems--solutions)
- [Features](#-features)
- [Technology Stack](#-technology-stack)
- [Smart Contract Architecture](#-smart-contract-architecture)
- [Getting Started](#-getting-started)
- [User Guide](#-user-guide)
- [API Reference](#-api-reference)
- [Security Considerations](#-security-considerations)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [Links & Resources](#-links--resources)

---

## 🌟 Overview

**OnLoan** is a next-generation decentralized finance (DeFi) lending protocol built on the **Stellar blockchain** using **Soroban smart contracts**. We're revolutionizing peer-to-peer lending by combining the speed and low costs of Stellar with the security and programmability of smart contracts.

### 💡 Value Proposition

| Feature | Benefit |
|---------|---------|
| **Pool-Based Lending** | Lenders deposit stablecoins (USDC) and earn competitive APY without active management |
| **Instant Collateralized Loans** | Borrowers get immediate access to funds with XLM or Stellar assets as collateral |
| **On-Chain Credit Scoring** | Build your DeFi reputation through responsible borrowing behavior |
| **Automated Liquidations** | Smart contracts ensure protocol security with real-time price oracle integration |
| **Multiple Loan Types** | Personal (8% APR), Home (5% APR), Business (10% APR), Auto (6% APR) |

### 🚀 Why Stellar?

- ⚡ **3-5 Second Finality** - Near-instant transaction confirmation
- 💰 **~$0.0001 Transaction Fees** - Making micro-loans economically viable
- 🔄 **Built-in DEX** - Seamless asset swaps and liquidity
- 🌐 **Global Accessibility** - Designed for financial inclusion
- 🏦 **Anchor Integration** - Fiat on/off ramps for real-world utility
- ✨ **Fee Sponsorship** - Improved UX by sponsoring user transaction fees

---

## 🔧 Problems & Solutions

<table>
<tr>
<th width="50%">❌ Problem</th>
<th width="50%">✅ OnLoan Solution</th>
</tr>
<tr>
<td>
<strong>Volatile Repayment Value</strong><br/>
Crypto volatility makes loan repayment amounts unpredictable
</td>
<td>
<strong>Stablecoin-Based Lending</strong><br/>
All loans denominated in USDC, eliminating repayment uncertainty
</td>
</tr>
<tr>
<td>
<strong>Over-Collateralization Barriers</strong><br/>
Most DeFi protocols require 150%+ collateral, locking up capital
</td>
<td>
<strong>Dynamic Collateral Ratios</strong><br/>
Credit scoring enables 100-130% collateral for trusted borrowers
</td>
</tr>
<tr>
<td>
<strong>No Reputation System</strong><br/>
Past responsible behavior isn't rewarded in traditional DeFi
</td>
<td>
<strong>On-Chain Credit Scoring</strong><br/>
Build your score with each successful repayment, unlock better rates
</td>
</tr>
<tr>
<td>
<strong>Fragmented Liquidity</strong><br/>
P2P lending requires waiting for counterparty matching
</td>
<td>
<strong>Pooled Liquidity Model</strong><br/>
Instant loan availability from shared lending pools
</td>
</tr>
<tr>
<td>
<strong>Slow Liquidations</strong><br/>
Delayed liquidations lead to bad debt accumulation
</td>
<td>
<strong>Automated Smart Contract Liquidations</strong><br/>
Real-time price monitoring with instant liquidation triggers
</td>
</tr>
<tr>
<td>
<strong>High Transaction Fees</strong><br/>
Ethereum gas fees make small loans impractical
</td>
<td>
<strong>Stellar's Micro-Fee Structure</strong><br/>
$0.0001 fees enable loans as small as $10
</td>
</tr>
</table>

---

## ✨ Features

### 💰 For Lenders

| Feature | Description |
|---------|-------------|
| **Pool Deposits** | Deposit USDC into lending pools and start earning immediately |
| **Passive APY** | Earn competitive yields (5-15% APY) based on pool utilization |
| **Real-Time Analytics** | Track earnings, pool health, and utilization metrics |
| **Flexible Withdrawals** | Withdraw available liquidity anytime without penalties |
| **Risk Transparency** | Full visibility into pool composition and borrower credit tiers |

### 🏦 For Borrowers

| Feature | Description |
|---------|-------------|
| **Instant Loans** | Get approved and funded within seconds |
| **Dual Collateral Options** | Use XLM or USDC as collateral |
| **Flexible Terms** | Choose loan duration from 30 to 365 days |
| **Partial Repayments** | Pay back any amount at any time |
| **Credit Building** | Improve your on-chain credit score with each successful repayment |
| **Multiple Loan Types** | Personal, Home, Business, and Auto loans with competitive rates |

### ⚙️ Platform Features

| Feature | Description |
|---------|-------------|
| **Transaction History** | Complete record of all lending and borrowing activities |
| **Credit Score Dashboard** | Visual representation of your credit tier and benefits |
| **Pool Overview** | Real-time metrics on all available lending pools |
| **Liquidation Monitoring** | Track collateral health and receive alerts |
| **Multi-Loan Management** | Manage multiple active loans from a single dashboard |
| **Mobile Responsive** | Full functionality on any device |

### 📊 Loan Types & Rates

```
┌─────────────────────────────────────────────────────────────────┐
│                     OnLoan Rate Structure                        │
├─────────────────┬─────────┬────────────────┬───────────────────┤
│   Loan Type     │   APR   │  Max Duration  │  Min Collateral   │
├─────────────────┼─────────┼────────────────┼───────────────────┤
│   🏠 Home       │   5%    │   365 days     │   120%            │
│   🚗 Auto       │   6%    │   180 days     │   125%            │
│   👤 Personal   │   8%    │   90 days      │   130%            │
│   💼 Business   │   10%   │   365 days     │   135%            │
└─────────────────┴─────────┴────────────────┴───────────────────┘
```

### 🎯 Credit Score Tiers

| Tier | Score Range | Collateral Requirement | Rate Discount |
|------|-------------|----------------------|---------------|
| 🥇 **Platinum** | 800-850 | 100% | 2.0% off |
| 🥈 **Gold** | 700-799 | 110% | 1.5% off |
| 🥉 **Silver** | 600-699 | 120% | 1.0% off |
| 🔵 **Bronze** | 500-599 | 130% | 0.5% off |
| ⚪ **New** | 0-499 | 150% | None |

---

## 🛠 Technology Stack

### Smart Contracts
```
┌─────────────────────────────────────────────────────────────────┐
│                    Soroban Smart Contracts                       │
│                   (Rust-based on Stellar)                        │
├─────────────────────────────────────────────────────────────────┤
│  • Type-safe Rust development                                    │
│  • WASM compilation for Stellar VM                               │
│  • Native Stellar asset integration                              │
│  • Predictable gas costs                                         │
└─────────────────────────────────────────────────────────────────┘
```

### Full Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Smart Contracts** | Soroban (Rust) | On-chain business logic |
| **Blockchain SDK** | stellar-sdk | JavaScript/TypeScript integration |
| **Frontend** | Next.js 14 + React 18 | Modern web application |
| **Language** | TypeScript 5.0 | Type-safe development |
| **Styling** | Tailwind CSS | Purple/white professional theme |
| **State Management** | Zustand | Lightweight state management |
| **Wallet Integration** | Freighter, Lobstr, Albedo | Multi-wallet support |
| **Price Oracles** | Stellar Oracle / Band Protocol | Real-time asset pricing |
| **Data Queries** | Stellar Horizon API | Blockchain data access |
| **Testing** | Jest + Soroban Test Framework | Comprehensive testing |

### 🎨 Design System

```css
/* OnLoan Color Palette */
--primary-purple: #8B5CF6;
--primary-dark: #7C3AED;
--primary-light: #A78BFA;
--accent-white: #FFFFFF;
--background-dark: #1F1B2E;
--text-primary: #F8FAFC;
--success-green: #10B981;
--warning-yellow: #F59E0B;
--danger-red: #EF4444;
```

---

## 🏗 Smart Contract Architecture

### Contract Overview

```mermaid
graph TB
    subgraph "OnLoan Protocol"
        LP[LendingPool.rs] --> |"Deposits/Withdrawals"| CM[CollateralManager.rs]
        LM[LoanManager.rs] --> |"Collateral Lock"| CM
        LM --> |"Interest Calc"| IC[InterestCalculator.rs]
        CM --> |"Price Feed"| PO[PriceOracle.rs]
        LM --> |"Score Update"| CS[CreditScore.rs]
        IC --> |"Rate Lookup"| CS
    end
    
    subgraph "External"
        FW[Freighter Wallet] --> LP
        FW --> LM
        HZ[Horizon API] --> LP
        BP[Band Protocol] --> PO
    end
```

### Contract Descriptions

#### 1️⃣ LendingPool.rs
Manages the core liquidity pool operations.

```rust
// Core Functions
pub fn deposit(env: Env, lender: Address, amount: i128) -> Result<(), Error>;
pub fn withdraw(env: Env, lender: Address, amount: i128) -> Result<(), Error>;
pub fn get_pool_stats(env: Env) -> PoolStats;
pub fn calculate_apy(env: Env) -> i128;
pub fn distribute_interest(env: Env) -> Result<(), Error>;
```

**Responsibilities:**
- Accept USDC deposits from lenders
- Track individual lender balances and earnings
- Calculate and distribute APY based on utilization
- Manage available liquidity for borrowers
- Handle withdrawal requests

#### 2️⃣ LoanManager.rs
Handles the complete loan lifecycle.

```rust
// Core Functions
pub fn create_loan(
    env: Env,
    borrower: Address,
    amount: i128,
    loan_type: LoanType,
    duration_days: u32,
    collateral_asset: Asset
) -> Result<LoanId, Error>;

pub fn repay(env: Env, loan_id: LoanId, amount: i128) -> Result<RepaymentResult, Error>;
pub fn get_loan_details(env: Env, loan_id: LoanId) -> LoanDetails;
pub fn get_user_loans(env: Env, user: Address) -> Vec<Loan>;
```

**Responsibilities:**
- Create new loans with specified parameters
- Track loan status (Active, Repaid, Defaulted, Liquidated)
- Process partial and full repayments
- Calculate remaining balances and due dates
- Emit events for loan state changes

#### 3️⃣ CollateralManager.rs
Manages all collateral operations and liquidations.

```rust
// Core Functions
pub fn deposit_collateral(
    env: Env,
    borrower: Address,
    loan_id: LoanId,
    asset: Asset,
    amount: i128
) -> Result<(), Error>;

pub fn check_health_factor(env: Env, loan_id: LoanId) -> HealthFactor;
pub fn liquidate(env: Env, loan_id: LoanId, liquidator: Address) -> Result<LiquidationResult, Error>;
pub fn release_collateral(env: Env, loan_id: LoanId) -> Result<(), Error>;
```

**Responsibilities:**
- Lock collateral during loan creation
- Monitor collateral health factors in real-time
- Execute liquidations when health factor drops below threshold
- Release collateral upon successful repayment
- Support multiple collateral asset types

#### 4️⃣ CreditScore.rs
Tracks and manages on-chain credit reputation.

```rust
// Core Functions
pub fn get_score(env: Env, user: Address) -> CreditScore;
pub fn update_score(env: Env, user: Address, action: ScoreAction) -> Result<CreditScore, Error>;
pub fn get_tier(env: Env, user: Address) -> CreditTier;
pub fn calculate_collateral_requirement(env: Env, user: Address) -> i128;
pub fn calculate_rate_discount(env: Env, user: Address) -> i128;
```

**Score Actions:**
- `+50` points: Full loan repayment on time
- `+25` points: Partial repayment on schedule
- `-100` points: Missed payment
- `-200` points: Liquidation event
- `+10` points: Maintaining loan for 30+ days

#### 5️⃣ InterestCalculator.rs
Computes interest rates dynamically.

```rust
// Core Functions
pub fn calculate_interest(
    env: Env,
    principal: i128,
    loan_type: LoanType,
    duration_days: u32,
    credit_tier: CreditTier
) -> InterestDetails;

pub fn calculate_accrued_interest(env: Env, loan_id: LoanId) -> i128;
pub fn get_base_rate(env: Env, loan_type: LoanType) -> i128;
```

**Rate Calculation:**
```
Final Rate = Base Rate - Credit Discount + Utilization Premium
```

#### 6️⃣ PriceOracle.rs
Fetches and validates asset prices.

```rust
// Core Functions
pub fn get_price(env: Env, asset: Asset) -> Result<Price, Error>;
pub fn get_xlm_price(env: Env) -> Result<i128, Error>;
pub fn update_price(env: Env, asset: Asset, price: i128, timestamp: u64) -> Result<(), Error>;
pub fn validate_price_freshness(env: Env, asset: Asset) -> bool;
```

**Supported Price Feeds:**
- XLM/USD
- USDC/USD
- ETH/USD (wrapped)
- BTC/USD (wrapped)

### Data Flow Diagram

```mermaid
sequenceDiagram
    participant B as Borrower
    participant LM as LoanManager
    participant CM as CollateralManager
    participant LP as LendingPool
    participant CS as CreditScore
    participant PO as PriceOracle
    
    B->>LM: Request Loan
    LM->>CS: Get Credit Tier
    CS-->>LM: Return Tier & Collateral Req
    LM->>PO: Get Collateral Price
    PO-->>LM: Return Asset Price
    B->>CM: Deposit Collateral
    CM->>PO: Validate Collateral Value
    PO-->>CM: Confirm Value
    CM-->>LM: Collateral Locked
    LM->>LP: Request Funds
    LP-->>B: Transfer USDC
    LM-->>B: Loan Created
    
    Note over B,PO: Loan Repayment Flow
    
    B->>LM: Repay Loan
    LM->>CS: Update Credit Score
    LM->>LP: Return Funds + Interest
    LM->>CM: Release Collateral
    CM-->>B: Return Collateral
```

---

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

```bash
# Node.js 18+ and npm
node --version  # Should be >= 18.0.0

# Rust and Cargo
rustc --version  # Should be >= 1.70.0

# Soroban CLI
soroban --version  # Should be >= 20.0.0

# Stellar CLI
stellar --version
```

### Installation

#### 1. Clone the Repository

```bash
git clone https://github.com/onloan/onloan-stellar.git
cd onloan-stellar
```

#### 2. Install Dependencies

```bash
# Install frontend dependencies
npm install

# Install Rust dependencies (for smart contracts)
cd contracts
cargo build
```

#### 3. Environment Setup

```bash
# Copy environment template
cp .env.example .env.local

# Configure your environment variables
```

```env
# .env.local
NEXT_PUBLIC_STELLAR_NETWORK=testnet
NEXT_PUBLIC_HORIZON_URL=https://horizon-testnet.stellar.org
NEXT_PUBLIC_SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
NEXT_PUBLIC_LENDING_POOL_CONTRACT=CDLZ...
NEXT_PUBLIC_LOAN_MANAGER_CONTRACT=CBXK...
NEXT_PUBLIC_COLLATERAL_MANAGER_CONTRACT=CCDE...
NEXT_PUBLIC_CREDIT_SCORE_CONTRACT=CGHT...
NEXT_PUBLIC_FREIGHTER_ENABLED=true
```

#### 4. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the application.

### Smart Contract Deployment

#### 1. Build Contracts

```bash
cd contracts

# Build all contracts
soroban contract build

# Optimize for deployment
soroban contract optimize --wasm target/wasm32-unknown-unknown/release/lending_pool.wasm
soroban contract optimize --wasm target/wasm32-unknown-unknown/release/loan_manager.wasm
soroban contract optimize --wasm target/wasm32-unknown-unknown/release/collateral_manager.wasm
soroban contract optimize --wasm target/wasm32-unknown-unknown/release/credit_score.wasm
soroban contract optimize --wasm target/wasm32-unknown-unknown/release/interest_calculator.wasm
soroban contract optimize --wasm target/wasm32-unknown-unknown/release/price_oracle.wasm
```

#### 2. Deploy to Testnet

```bash
# Configure network
soroban config network add testnet \
  --rpc-url https://soroban-testnet.stellar.org \
  --network-passphrase "Test SDF Network ; September 2015"

# Deploy LendingPool
soroban contract deploy \
  --wasm target/wasm32-unknown-unknown/release/lending_pool.wasm \
  --network testnet \
  --source YOUR_SECRET_KEY

# Deploy remaining contracts (repeat for each)
```

#### 3. Initialize Contracts

```bash
# Initialize LendingPool with USDC asset
soroban contract invoke \
  --id YOUR_LENDING_POOL_ID \
  --network testnet \
  --source YOUR_SECRET_KEY \
  -- initialize \
  --admin YOUR_ADMIN_ADDRESS \
  --usdc_asset USDC_ASSET_ID
```

### Testing

```bash
# Run smart contract tests
cd contracts
cargo test

# Run frontend tests
npm run test

# Run e2e tests
npm run test:e2e

# Run coverage
npm run test:coverage
```

---

## 📖 User Guide

### 🏦 Lender Flow

```mermaid
graph LR
    A[Connect Wallet] --> B[Navigate to Lend]
    B --> C[Enter USDC Amount]
    C --> D[Approve Transaction]
    D --> E[Deposit Confirmed]
    E --> F[Track Earnings]
    F --> G[Withdraw Anytime]
```

#### Step 1: Connect Your Wallet
1. Click **"Connect Wallet"** in the top navigation
2. Choose your preferred wallet (Freighter, Lobstr, or Albedo)
3. Approve the connection request

#### Step 2: Deposit USDC
1. Navigate to the **"Lend"** tab
2. Enter the amount of USDC you want to deposit
3. Review the current APY and pool statistics
4. Click **"Deposit"** and confirm the transaction

#### Step 3: Track Your Earnings
1. View your portfolio on the **"Dashboard"**
2. Monitor your accrued interest in real-time
3. Track pool utilization and health metrics

#### Step 4: Withdraw
1. Navigate to **"My Portfolio"**
2. Click **"Withdraw"**
3. Enter the amount (up to available liquidity)
4. Confirm the transaction

### 💳 Borrower Flow

```mermaid
graph LR
    A[Connect Wallet] --> B[Check Credit Score]
    B --> C[Choose Loan Type]
    C --> D[Set Parameters]
    D --> E[Deposit Collateral]
    E --> F[Receive Funds]
    F --> G[Repay & Build Credit]
```

#### Step 1: Check Your Credit Score
1. Connect your wallet
2. View your credit score on the **"Dashboard"**
3. See your current tier and benefits

#### Step 2: Request a Loan
1. Navigate to the **"Borrow"** tab
2. Select your loan type (Personal, Home, Business, Auto)
3. Enter the desired loan amount
4. Choose your collateral asset (XLM or USDC)
5. Select loan duration (30-365 days)

#### Step 3: Review Terms
1. Review the interest rate (with any credit discounts)
2. Confirm the required collateral amount
3. View the repayment schedule

#### Step 4: Deposit Collateral & Receive Funds
1. Deposit the required collateral
2. Confirm the loan creation transaction
3. USDC is instantly transferred to your wallet

#### Step 5: Repay & Build Credit
1. Make repayments anytime through the **"My Loans"** tab
2. Choose partial or full repayment
3. Build your credit score with on-time payments
4. Receive your collateral back upon full repayment

---

## 📚 API Reference

### Contract Interfaces

#### LendingPool

```typescript
interface LendingPool {
  // Deposit USDC into the pool
  deposit(amount: bigint): Promise<TransactionResult>;
  
  // Withdraw USDC from the pool
  withdraw(amount: bigint): Promise<TransactionResult>;
  
  // Get pool statistics
  getPoolStats(): Promise<PoolStats>;
  
  // Get user's pool balance
  getUserBalance(address: string): Promise<UserBalance>;
  
  // Calculate current APY
  getCurrentAPY(): Promise<number>;
}

interface PoolStats {
  totalDeposits: bigint;
  totalBorrowed: bigint;
  availableLiquidity: bigint;
  utilizationRate: number;
  currentAPY: number;
}
```

#### LoanManager

```typescript
interface LoanManager {
  // Create a new loan
  createLoan(params: CreateLoanParams): Promise<Loan>;
  
  // Repay loan (partial or full)
  repay(loanId: string, amount: bigint): Promise<RepaymentResult>;
  
  // Get loan details
  getLoan(loanId: string): Promise<Loan>;
  
  // Get all loans for a user
  getUserLoans(address: string): Promise<Loan[]>;
}

interface CreateLoanParams {
  amount: bigint;
  loanType: 'personal' | 'home' | 'business' | 'auto';
  durationDays: number;
  collateralAsset: 'XLM' | 'USDC';
  collateralAmount: bigint;
}

interface Loan {
  id: string;
  borrower: string;
  principal: bigint;
  interestRate: number;
  collateral: bigint;
  collateralAsset: string;
  startDate: number;
  endDate: number;
  status: 'active' | 'repaid' | 'defaulted' | 'liquidated';
  amountRepaid: bigint;
}
```

#### CreditScore

```typescript
interface CreditScore {
  // Get user's credit score
  getScore(address: string): Promise<CreditScoreData>;
  
  // Get credit tier
  getTier(address: string): Promise<CreditTier>;
  
  // Get collateral requirement for tier
  getCollateralRequirement(address: string): Promise<number>;
}

interface CreditScoreData {
  score: number;
  tier: CreditTier;
  totalLoans: number;
  successfulRepayments: number;
  missedPayments: number;
  collateralRequirement: number;
  rateDiscount: number;
}

type CreditTier = 'platinum' | 'gold' | 'silver' | 'bronze' | 'new';
```

### REST API Endpoints

```typescript
// Pool endpoints
GET  /api/pools                    // List all lending pools
GET  /api/pools/:id               // Get pool details
GET  /api/pools/:id/stats         // Get pool statistics

// Loan endpoints
GET  /api/loans                    // List user's loans
POST /api/loans                    // Create new loan
GET  /api/loans/:id               // Get loan details
POST /api/loans/:id/repay         // Repay loan

// User endpoints
GET  /api/users/:address/credit   // Get credit score
GET  /api/users/:address/history  // Get transaction history
GET  /api/users/:address/portfolio // Get portfolio summary

// Price endpoints
GET  /api/prices/:asset           // Get current asset price
GET  /api/prices                  // Get all asset prices
```

### WebSocket Events

```typescript
// Subscribe to real-time updates
const ws = new WebSocket('wss://api.onloan.io/ws');

ws.on('pool:update', (data: PoolUpdate) => {
  // Handle pool state changes
});

ws.on('loan:statusChange', (data: LoanStatusChange) => {
  // Handle loan status updates
});

ws.on('price:update', (data: PriceUpdate) => {
  // Handle price feed updates
});

ws.on('liquidation:alert', (data: LiquidationAlert) => {
  // Handle liquidation warnings
});
```

---

## 🔒 Security Considerations

### Smart Contract Security

| Measure | Implementation |
|---------|----------------|
| **Reentrancy Protection** | All external calls follow checks-effects-interactions pattern |
| **Integer Overflow** | Rust's safe math with explicit overflow handling |
| **Access Control** | Role-based permissions with admin multi-sig |
| **Pausability** | Emergency pause functionality for all contracts |
| **Upgrade Pattern** | Transparent proxy pattern for contract upgrades |

### Oracle Security

- **Multiple Price Sources**: Aggregated from Band Protocol, Stellar DEX, and trusted validators
- **Staleness Checks**: Prices rejected if older than 5 minutes
- **Deviation Bounds**: Price updates rejected if >5% deviation from median
- **Heartbeat Monitoring**: Automated alerts for oracle downtime

### Liquidation Safety

```
Health Factor = (Collateral Value × Liquidation Threshold) / Debt Value

Liquidation Trigger: Health Factor < 1.0
Liquidation Bonus: 5% for liquidators
Maximum Liquidation: 50% of position per transaction
```

### Audit Status

| Audit | Firm | Status | Report |
|-------|------|--------|--------|
| Smart Contract Audit | TBD | Planned | - |
| Economic Audit | TBD | Planned | - |
| Penetration Testing | TBD | Planned | - |

### Bug Bounty Program

We're committed to security and offer rewards for responsible disclosure:

| Severity | Reward |
|----------|--------|
| Critical | $10,000 - $50,000 |
| High | $5,000 - $10,000 |
| Medium | $1,000 - $5,000 |
| Low | $100 - $1,000 |

Report vulnerabilities to: [security@onloan.io](mailto:security@onloan.io)

---

## 🗺 Roadmap

### Phase 1: Foundation (Q1 2026) ✅
- [x] Core smart contract development
- [x] Basic lending pool functionality
- [x] XLM collateral support
- [x] Testnet deployment
- [x] Frontend MVP

### Phase 2: Enhancement (Q2 2026) 🔄
- [ ] Credit scoring system launch
- [ ] Multiple collateral asset support
- [ ] Advanced liquidation engine
- [ ] Mobile-responsive redesign
- [ ] Mainnet beta launch

### Phase 3: Expansion (Q3 2026) 📋
- [ ] Fiat on/off ramps via Stellar Anchors
- [ ] Additional loan types
- [ ] Institutional lending pools
- [ ] Governance token launch
- [ ] DAO formation

### Phase 4: Scale (Q4 2026) 📋
- [ ] Cross-chain collateral (Ethereum, Polygon)
- [ ] Automated credit scoring with ML
- [ ] White-label solution for institutions
- [ ] Mobile native apps (iOS/Android)
- [ ] Global expansion and localization

---

## 🤝 Contributing

We welcome contributions from the community! Here's how you can help:

### Getting Started

1. **Fork the Repository**
   ```bash
   git fork https://github.com/onloan/onloan-stellar.git
   ```

2. **Create a Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make Your Changes**
   - Follow the existing code style
   - Add tests for new functionality
   - Update documentation as needed

4. **Submit a Pull Request**
   - Provide a clear description of changes
   - Reference any related issues
   - Ensure all tests pass

### Development Guidelines

- **Code Style**: Follow Rust formatting guidelines and TypeScript/ESLint rules
- **Commits**: Use conventional commit messages (`feat:`, `fix:`, `docs:`, etc.)
- **Testing**: Maintain >80% test coverage
- **Documentation**: Update README and inline docs for new features

### Areas for Contribution

- 🐛 Bug fixes and improvements
- 📖 Documentation enhancements
- 🧪 Test coverage expansion
- 🌐 Internationalization
- 🎨 UI/UX improvements
- 🔧 Smart contract optimizations

### Code of Conduct

Please read our [Code of Conduct](CODE_OF_CONDUCT.md) before contributing.

---

## 🔗 Links & Resources

### Official Links

| Resource | Link |
|----------|------|
| 🌐 **Live Demo** | [https://onloan.stellar.app](https://onloan.stellar.app) |
| 📊 **Pitch Deck** | [https://docs.onloan.io/pitch](https://docs.onloan.io/pitch) |
| 🎬 **Demo Video** | [https://youtube.com/onloan-demo](https://youtube.com/onloan-demo) |
| 📚 **Documentation** | [https://docs.onloan.io](https://docs.onloan.io) |
| 🐦 **Twitter** | [@OnLoanDeFi](https://twitter.com/OnLoanDeFi) |
| 💬 **Discord** | [Join our community](https://discord.gg/onloan) |

### Contract Addresses (Testnet)

```
LendingPool:       CDLZXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
LoanManager:       CBXKXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
CollateralManager: CCDEXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
CreditScore:       CGHTXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
InterestCalculator:CJKLXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
PriceOracle:       CMNPXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

### Stellar Resources

- [Stellar Developer Docs](https://developers.stellar.org)
- [Soroban Documentation](https://soroban.stellar.org/docs)
- [Stellar Laboratory](https://laboratory.stellar.org)
- [Horizon API Reference](https://developers.stellar.org/api/horizon)

---

<div align="center">

## 💜 Built with Love on Stellar

**OnLoan** - Democratizing Access to Credit

[![Stellar](https://img.shields.io/badge/Powered%20by-Stellar-7C3AED?style=for-the-badge&logo=stellar&logoColor=white)](https://stellar.org)

[Website](https://onloan.io) • [Documentation](https://docs.onloan.io) • [Twitter](https://twitter.com/OnLoanDeFi) • [Discord](https://discord.gg/onloan)

---

**Made for Stellar Build Challenge 2026** 🚀

*Empowering financial inclusion through decentralized lending*

</div>

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2026 OnLoan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
