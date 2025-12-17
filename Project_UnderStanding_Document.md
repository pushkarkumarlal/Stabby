# Project Understanding Document: Stabby Protocol

## 1. Project Vision

Stabby is a decentralized, crypto-collateralized stablecoin system. Its goal is to provide a $1.00 USD-pegged digital asset that is censorship-resistant, transparent, and entirely managed by autonomous smart contracts rather than a centralized company.

## 2. Core System Architecture

The protocol consists of three main components interacting on the blockchain:

- **The Engine**: The "brain" of the protocol. It handles minting, burning, and monitoring user health.
- **The Token**: An ERC-20 compliant token that represents the stablecoin itself.
- **The Oracle Service (Chainlink)**: Provides real-time market prices for ETH and BTC to the Engine.

## 3. Functional Requirements

### A. User Actions

| Function | Description |
|----------|-------------|
| **Deposit & Mint** | User locks ETH/BTC and receives Stabby tokens (max 66% of collateral value). |
| **Redeem & Repay** | User returns Stabby tokens to the contract to "burn" them and unlock their collateral. |
| **Withdraw** | User takes back excess collateral if their Health Factor is high enough. |

### B. System Actions (Autonomous)

| Function | Description |
|----------|-------------|
| **Health Check** | Continuous math check: `Total Collateral Value / Total Debt`. |
| **Liquidation** | If Health Factor < 1.1, the system allows external liquidators to buy the collateral at a discount. |
| **Price Update** | Frequent calls to Chainlink to update internal valuation of reserves. |

## 4. The Safety Logic (The "Red Lines")

- **Minimum Collateral Ratio (MCR): 150%**
  - Logic: To get 100 Stabby, you need $150 in ETH/BTC.

- **Liquidation Threshold: 110%**
  - Logic: If ETH price drops so that your $150 becomes $110, you are sold.

- **Liquidation Bonus: 10%**
  - Logic: Liquidators get a 10% discount on your ETH to encourage fast cleanup.

## 5. Technical Stack

- **Language**: Solidity (0.8.x)
- **Framework**: Foundry (Recommended for advanced testing and security)
- **Libraries**: OpenZeppelin (for secure ERC-20 and Reentrancy protection)
- **External Data**: Chainlink AggregatorV3 (Price Oracles)

## 6. Success Metrics

1. **Solvency**: The system must never have more debt (Stabby) than it has value (ETH).
2. **Stability**: The market price of Stabby on exchanges must stay within $0.99 – $1.01.
3. **Efficiency**: High speed of liquidation to prevent "bad debt" during a market crash.
