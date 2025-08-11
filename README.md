# ChainLink Protocol

> **Institutional Bitcoin-Stacks Gateway**

A battle-tested, cryptographically secure bridge enabling seamless Bitcoin-to-Stacks asset migration with institutional-grade security and regulatory compliance.

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Clarity](https://img.shields.io/badge/Clarity-v3-orange.svg)](https://clarity-lang.org/)
[![Stacks](https://img.shields.io/badge/Stacks-2.1+-purple.svg)](https://stacks.org/)
[![Tests](https://img.shields.io/badge/Tests-Vitest-green.svg)](https://vitest.dev/)

## 🚀 Overview

ChainLink Protocol revolutionizes cross-chain asset transfers by providing a secure, decentralized bridge between Bitcoin's Layer 1 and Stacks' smart contract ecosystem. Built with enterprise requirements in mind, this protocol implements cutting-edge consensus mechanisms, automated risk management, and real-time fraud detection to ensure maximum capital efficiency while maintaining Bitcoin's security guarantees.

### Key Features

- **🔒 Institutional-Grade Security**: Byzantine Fault Tolerant multi-validator consensus with 3/5 security threshold
- **⚡ Advanced Cryptography**: ECDSA secp256k1 signature verification with Taproot support
- **🛡️ Risk Management**: Automated deposit limits and emergency response protocols  
- **📊 Regulatory Compliance**: Built-in AML compliance with address screening capabilities
- **🔄 Real-Time Processing**: UTXO monitoring with conflict resolution mechanisms
- **🏛️ Enterprise Ready**: Hardware Security Module support and quantum-resistant proofs

## 🏗️ Architecture

### Core Components

```
┌─────────────────────────────────────────────────────────────┐
│                    ChainLink Protocol                       │
├─────────────────────────────────────────────────────────────┤
│  Bitcoin L1          │              │      Stacks L2        │
│  ┌─────────────┐     │   Validator  │   ┌─────────────┐     │
│  │ BTC Deposit │────▶│   Network    │──▶│ STX Balance │     │
│  │ Monitoring  │     │   (3/5 BFT)  │   │ Management  │     │
│  └─────────────┘     │              │   └─────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### Security Model

- **Multi-Validator Consensus**: Minimum 3 validators required for Byzantine fault tolerance
- **Cryptographic Proofs**: secp256k1 ECDSA signatures with 65-byte attestations
- **Time-Lock Protection**: 24-hour emergency withdrawal timelock (144 blocks)
- **Amount Validation**: 0.001 BTC minimum, 10 BTC maximum deposit limits

## 📋 Prerequisites

- **Clarinet**: >= 2.0.0
- **Node.js**: >= 18.0.0
- **Stacks CLI**: Latest version
- **Bitcoin Core**: For mainnet integration

## 🛠️ Installation

1. **Clone the Repository**

   ```bash
   git clone https://github.com/nanz-nft/chain-link.git
   cd chain-link
   ```

2. **Install Dependencies**

   ```bash
   npm install
   ```

3. **Verify Installation**

   ```bash
   clarinet check
   ```

## 🧪 Development

### Running Tests

```bash
# Run all tests
npm test

# Run tests with coverage
npm run test:report

# Watch mode for development
npm run test:watch
```

### Contract Validation

```bash
# Check contract syntax and types
clarinet check

# Format contracts
clarinet fmt --in-place

# Run static analysis
clarinet analyze
```

### Local Development Environment

```bash
# Start Clarinet console
clarinet console

# Deploy to devnet
clarinet deploy --devnet
```

## 📖 API Reference

### Core Functions

#### Administrative Functions

- **`initialize-bridge()`**
  - Initializes the bridge protocol
  - **Access**: Contract deployer only
  - **Returns**: `(response bool uint)`

- **`pause-bridge()`**
  - Emergency pause functionality
  - **Access**: Contract deployer only
  - **Returns**: `(response bool uint)`

#### Validator Management

- **`add-validator(validator: principal)`**
  - Adds a new validator to the network
  - **Parameters**: `validator` - Principal address of the new validator
  - **Access**: Contract deployer only
  - **Returns**: `(response bool uint)`

- **`remove-validator(validator: principal)`**
  - Removes a validator from the network
  - **Parameters**: `validator` - Principal address to remove
  - **Access**: Contract deployer only
  - **Returns**: `(response bool uint)`

#### Bridge Operations

- **`initiate-deposit(tx-hash, amount, recipient, btc-sender)`**
  - Initiates a cross-chain deposit from Bitcoin
  - **Parameters**:
    - `tx-hash: (buff 32)` - Bitcoin transaction hash
    - `amount: uint` - Amount in satoshis
    - `recipient: principal` - Stacks recipient address
    - `btc-sender: (buff 33)` - Bitcoin sender public key
  - **Access**: Validators only
  - **Returns**: `(response bool uint)`

- **`confirm-deposit(tx-hash, signature)`**
  - Validates and confirms a deposit with cryptographic proof
  - **Parameters**:
    - `tx-hash: (buff 32)` - Bitcoin transaction hash
    - `signature: (buff 65)` - ECDSA secp256k1 signature
  - **Access**: Validators only
  - **Returns**: `(response bool uint)`

- **`withdraw(amount, btc-recipient)`**
  - Initiates withdrawal back to Bitcoin
  - **Parameters**:
    - `amount: uint` - Amount to withdraw in satoshis
    - `btc-recipient: (buff 34)` - Bitcoin recipient address (Bech32)
  - **Access**: Bridge users
  - **Returns**: `(response bool uint)`

#### Emergency Functions

- **`emergency-withdraw(amount, recipient)`**
  - Emergency withdrawal with timelock protection
  - **Parameters**:
    - `amount: uint` - Amount to withdraw
    - `recipient: principal` - Emergency recipient
  - **Access**: Contract deployer only (after timelock)
  - **Returns**: `(response bool uint)`

### Read-Only Functions

- **`get-validator-status(validator: principal)`** - Check validator status
- **`get-bridge-balance(user: principal)`** - Get user's bridge balance
- **`validate-deposit-amount(amount: uint)`** - Validate deposit amount
- **`is-valid-tx-hash(tx-hash: (buff 32))`** - Validate Bitcoin transaction hash
- **`is-valid-signature(signature: (buff 65))`** - Validate cryptographic signature
- **`is-valid-btc-address(addr: (buff 34))`** - Validate Bitcoin address format

## 🔧 Configuration

### Network Parameters

| Parameter | Value | Description |
|-----------|--------|-------------|
| `MIN-DEPOSIT-AMOUNT` | 100,000 satoshis | Minimum deposit (0.001 BTC) |
| `MAX-DEPOSIT-AMOUNT` | 1,000,000,000 satoshis | Maximum deposit (10 BTC) |
| `REQUIRED-CONFIRMATIONS` | 6 blocks | Bitcoin confirmations required |
| `MIN-VALIDATORS` | 3 validators | Minimum validators for BFT |
| `EMERGENCY-TIMELOCK` | 144 blocks | Emergency timelock (24 hours) |

### Error Codes

#### Access Control (1000-1099)

- `1000`: Not authorized
- `1006`: Bridge paused
- `1007`: Invalid validator address

#### Transaction Validation (1001-1010)

- `1001`: Invalid amount
- `1002`: Insufficient balance
- `1003`: Invalid bridge status
- `1004`: Invalid signature
- `1005`: Already processed
- `1008`: Invalid recipient address
- `1009`: Invalid BTC address
- `1010`: Invalid transaction hash

#### Consensus & Timing (1011-1020)

- `1011`: Insufficient validators
- `1012`: Timelock not expired

## 🚀 Deployment

### Testnet Deployment

1. **Configure Network**

   ```bash
   # Edit settings/Testnet.toml
   clarinet deployments generate --testnet
   ```

2. **Deploy Contract**

   ```bash
   clarinet deployments apply --testnet
   ```

### Mainnet Deployment

1. **Security Audit**: Ensure comprehensive security audit completion
2. **Validator Setup**: Configure minimum 3 trusted validators
3. **Emergency Protocols**: Set up emergency response procedures
4. **Monitoring**: Deploy real-time monitoring infrastructure

```bash
# Mainnet deployment
clarinet deployments generate --mainnet
clarinet deployments apply --mainnet
```

## 🔒 Security Considerations

### Best Practices

1. **Validator Selection**: Choose geographically distributed, reputable validators
2. **Key Management**: Use hardware security modules for production keys
3. **Monitoring**: Implement 24/7 monitoring of bridge operations
4. **Incident Response**: Maintain emergency response procedures
5. **Regular Audits**: Conduct periodic security audits and penetration testing

### Known Limitations

- **Validator Trust**: Current model requires trusting validator majority
- **Bitcoin Finality**: Subject to Bitcoin reorganization risks (6+ confirmations mitigate)
- **Emergency Override**: Contract deployer retains emergency withdrawal capabilities

## 🧪 Testing

The project includes comprehensive test coverage:

```bash
# Run specific test suites
npx vitest run tests/bridge-operations.test.ts
npx vitest run tests/validator-management.test.ts
npx vitest run tests/security.test.ts
```

### Test Categories

- **Unit Tests**: Individual function testing
- **Integration Tests**: Multi-function workflow testing
- **Security Tests**: Attack vector and edge case testing
- **Performance Tests**: Gas optimization and throughput testing

## 📊 Monitoring & Analytics

### Key Metrics

- Total bridged volume
- Active validator count
- Average confirmation time
- Failed transaction rate
- Emergency event frequency

### Logging Events

All critical operations emit events for monitoring:

- Deposit initiations and confirmations
- Withdrawal requests
- Validator additions/removals
- Emergency protocol activations

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md).

### Development Workflow

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make changes and add tests
4. Run full test suite (`npm test`)
5. Commit changes (`git commit -m 'Add amazing feature'`)
6. Push to branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🏆 Acknowledgments

- Stacks Foundation for blockchain infrastructure
- Bitcoin Core development team
- Clarinet development team at Hiro
- Security audit partners
