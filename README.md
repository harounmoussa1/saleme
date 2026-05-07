# Cryptowallet – Web3 Mobile Application

> Non-custodial mobile wallet built on a custom EVM-compatible blockchain (Nexora).

## Overview

Cryptowallet is a full Web3 ecosystem built from scratch — a private blockchain, a native cryptocurrency, smart contracts, a mobile wallet, a faucet web app, and a Node.js API.

---

## Architecture
├── smart_contracts/    # Solidity smart contracts (Hardhat)
├── mobile_simple/      # React Native mobile wallet
├── nodejs_api/         # Node.js backend API
└── faucet_web/         # Faucet web interface

---

## Features

- **Nexora Blockchain** — custom EVM-compatible private chain with native coin (NXR)
- **Non-custodial wallet** — multi-account support, dynamic RPC network switching
- **AES-256 encryption** — secure local storage of private keys
- **Offline transaction signing** — sign transactions without internet exposure
- **Smart contracts** — custom contracts deployed on Nexora via Ethers.js
- **Faucet** — web interface to distribute NXR tokens for testing
- **Cloudflare Tunnel** — expose local blockchain node via public URL

---

## Tech Stack

| Layer | Tech |
|---|---|
| Blockchain | Hardhat, Solidity, EVM |
| Mobile | React Native, Ethers.js |
| Backend | Node.js |
| Faucet | HTML, JavaScript |
| Security | AES-256, Offline Signing |
| Tunnel | Cloudflare Tunnel |

---

## How to Run

### 1. Start the Nexora blockchain node
```bash
cd nodejs_api
npm install
node index.js
```

### 2. Deploy smart contracts
```bash
cd smart_contracts
npm install
npx hardhat run scripts/deploy.js --network nexora
```

### 3. Run the mobile wallet
```bash
cd mobile_simple
npm install
npx expo start
```

### 4. Run the faucet
```bash
cd faucet_web
# Open index.html in browser or serve with live-server
```

---

## Author

**Haroun Moussa** — ENISo, Applied Computer Science Engineering  
[LinkedIn](https://www.linkedin.com/in/harounmoussa/) · [GitHub](https://github.com/harounmoussa1)
