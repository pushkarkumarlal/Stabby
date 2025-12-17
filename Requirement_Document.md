# Stabby Protocol: Requirements Document

## 1. Functional Requirements (The "What")

These describe the specific behaviors and features the Stabby protocol must execute.

### A. Core Business Logic (Smart Contract Operations)

#### Collateral Management
- The system must allow users to deposit ETH or BTC into a unique "Vault" or "Account"
- The system must allow users to withdraw their collateral only if the remaining value maintains the Minimum Collateral Ratio (MCR) of 150%

#### Minting & Burning Engine
- Users can mint Stabby tokens up to 66% of their collateral's USD value
- Users must burn (repay) Stabby tokens to unlock their deposited collateral

#### Liquidation Logic
- The system must allow any public address to trigger a "Liquidation" call on a vault if its Health Factor falls below 1.1 (110% backing)
- The liquidator must pay the vault's debt in Stabby and receive the collateral at a 10% discount

#### Oracle Integration
- The system must pull real-time ETH/USD and BTC/USD prices from Chainlink AggregatorV3 before every mint, withdraw, or liquidation

### B. Data Operations & APIs

- **Vault Registry**: The contract must maintain a mapping of `User Address -> Vault Data` (collateral amount, debt amount)
- **Price Feeds**: An internal function must convert "Wei" (the smallest unit of ETH) to USD value to calculate the Health Factor
- **Event Logging**: The protocol must emit blockchain events (e.g., `event Minted()`, `event Liquidated()`) for all major actions so that frontend websites can show live data to users

### C. User Workflows

1. **Minting Workflow**  
   Connect Wallet → Deposit ETH → System checks Oracle → Mint Stabby → Update Vault mapping

2. **Repayment Workflow**  
   Connect Wallet → Send Stabby to Contract → Contract Burns Stabby → Release ETH to User

## 2. Non-Functional Requirements (The "How Well")

These describe the performance, security, and quality standards the protocol must meet.

### A. Performance & Scalability

- **Transaction Latency**: The system logic must execute within a single blockchain block (~12 seconds on Ethereum Mainnet)
- **Throughput**: The smart contract must handle unlimited concurrent vault creations (limited only by the blockchain's block gas limit)
- **Gas Efficiency**: The code must be optimized to ensure that minting and liquidating transactions are as cheap as possible for users

### B. Security Standards

- **Reentrancy Protection**: All functions that transfer ETH or tokens must use OpenZeppelin's `nonReentrant` modifier to prevent "double-spend" hacks
- **Price Manipulation Defense**: The protocol must reject oracle data that is "stale" (older than 3600 seconds) or shows extreme outliers
- **Access Control**: The protocol must be decentralized—no central "Admin" should have the power to withdraw user collateral

### C. Availability & Reliability

- **Uptime**: The protocol must be available 24/7/365 as long as the underlying blockchain (Ethereum) is running
- **Data Integrity**: The "Health Factor" calculation must be accurate to 18 decimal places to prevent rounding errors that could cause small losses

### D. Compliance & Standards

- **Token Standard**: Stabby must strictly follow the ERC-20 standard to ensure it can be traded on Uniswap, Coinbase, or any other wallet
- **Open Source**: All code must be verified on Etherscan so that users can audit the logic themselves
