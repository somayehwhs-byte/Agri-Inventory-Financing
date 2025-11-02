# Agri-Inventory-Financing

Warehouse receipt tokenization for collateralized lending

## Overview

Agri-Inventory-Financing is a blockchain-based system that enables farmers and agricultural businesses to unlock liquidity from their stored grain inventory through tokenized warehouse receipts. By converting physical warehouse receipts into NFTs with embedded quality metadata, this platform facilitates collateralized lending with transparent loan-to-value ratios and automated liquidation mechanisms.

## Problem Statement

Agricultural producers often face liquidity constraints despite holding valuable inventory in storage facilities. Traditional warehouse receipt financing is manual, slow, and lacks transparency. This system solves these challenges by:

- **Tokenizing warehouse receipts** as verifiable NFTs
- **Automating collateral management** with smart contract logic
- **Creating transparent lending pools** where depositors earn yields and borrowers access competitive rates

## System Architecture

The platform consists of three core smart contracts:

### 1. Receipt NFT Contract (`receipt-nft.clar`)

Tokenizes grain warehouse receipts with comprehensive quality metadata including:
- Grain type and quantity
- Storage location and facility
- Quality grade and moisture content
- Inspection date and expiration
- Ownership and transfer history

### 2. Collateral Manager Contract (`collateral-manager.clar`)

Manages the collateralization process with features including:
- Dynamic loan-to-value (LTV) ratio calculations
- Collateral valuation based on grain market prices
- Liquidation triggers and automated execution
- Risk assessment and collateral sufficiency checks

### 3. Lending Pool Contract (`lending-pool.clar`)

Facilitates the lending marketplace by:
- Managing depositor contributions and yield distribution
- Processing borrower loan requests and repayments
- Calculating interest rates based on pool utilization
- Tracking pool liquidity and health metrics

## Key Features

- **Transparent Collateralization**: All collateral positions are on-chain and verifiable
- **Automated Liquidations**: Smart contracts automatically trigger liquidations when LTV thresholds are breached
- **Quality-Based Valuation**: Loan amounts reflect actual grain quality and market conditions
- **Flexible Lending**: Depositors earn passive yields while borrowers access working capital
- **Secure Ownership**: NFT-based receipts ensure clear ownership and transfer rights

## Use Cases

1. **Farmers**: Store harvest, tokenize receipts, borrow against inventory for operational expenses
2. **Warehouse Operators**: Issue digital receipts, reduce fraud, streamline operations
3. **Lenders**: Earn yields by providing liquidity to the lending pool
4. **Grain Traders**: Use tokenized receipts for transparent grain transactions

## Technology Stack

- **Blockchain**: Stacks blockchain for Bitcoin-secured smart contracts
- **Smart Contract Language**: Clarity for secure, decidable contracts
- **Development Framework**: Clarinet for local development and testing

## Getting Started

### Prerequisites

- Clarinet CLI installed
- Node.js and npm (for testing)
- Git

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd Agri-Inventory-Financing

# Install dependencies
npm install

# Check contract syntax
clarinet check

# Run tests
npm test
```

### Contract Deployment

```bash
# Deploy to testnet
clarinet deployments apply --network testnet

# Deploy to mainnet
clarinet deployments apply --network mainnet
```

## Contract Interactions

### Mint a Warehouse Receipt NFT

```clarity
(contract-call? .receipt-nft mint-receipt 
  "Corn" 
  u10000 
  "Iowa Grain Elevator #42" 
  "Grade A" 
  u14)
```

### Register Collateral

```clarity
(contract-call? .collateral-manager register-collateral 
  u1 
  u50000)
```

### Deposit to Lending Pool

```clarity
(contract-call? .lending-pool deposit u100000)
```

### Borrow Against Collateral

```clarity
(contract-call? .lending-pool borrow u40000 u1)
```

## Security Considerations

- All contracts implement proper access controls
- Collateral valuations use conservative LTV ratios
- Liquidation mechanisms protect lender interests
- Receipt NFTs include expiration logic to prevent stale collateral

## Roadmap

- **Phase 1**: Core smart contract development and testing
- **Phase 2**: Integration with real-world warehouse systems
- **Phase 3**: Oracle integration for live grain price feeds
- **Phase 4**: Multi-commodity support expansion
- **Phase 5**: Mobile app for farmers and warehouse operators

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.

## License

MIT License

## Contact

For questions or support, please open an issue in the repository.

---

**Disclaimer**: This is experimental software. Use at your own risk. Always conduct thorough testing and audits before using in production.
