## Overview

A modern Game Hub Platform that unifies gameplay, digital asset trading, and platform services into one seamless ecosystem, user-friendly experience. The platform leverages blockchain technology where support asset ownership, transaction transparency, and security.

Players can access **games, trade supported digital assets, manage accounts, and track activity through unified dashboards**. Blockchain is used as an enabling technology rather than a core gameplay mechanic.

The current MVP focuses on:

- Core platform and trading infrastructure

- User and asset dashboards

- Wallet integration and transaction flows

  The gameplay layer is intentionally lightweight at this stage and will evolve in future iterations as the platform expands.

## Core Features

- **Game Hub Experience**: A decentralized platform for accessing games, managing accounts, and interacting with player-facing features in one place
- **Digital Asset Trading**: Buy, sell, and trade supported digital assets within the platform
- **Blockchain Integration**: Select on-chain functionality for asset ownership, transaction transparency, and security (used where it adds value, not as a core gameplay mechanic)
- **User Dashboards**: Clear views of balances, activity history, and asset performance
- **Platform Infrastructure**: Modular frontend and backend architecture designed for scalability and future expansion
- **MVP Focus**: Core trading flows and platform foundations, with gameplay and additional features planned for later iterations

## Tech Stack

- **Frontend**: React, TypeScript, TailwindCSS, Recharts/D3
- **Backend**: Node.js, REST APIs, PostgreSQL/MongoDB, Redis, Python
- **Mobile**: React Native, WalletConnect v2
- **Blockchain**: Solidity, Hardhat, Ethers.js, Chainlink; Token standards: ERC‑20, ERC‑1155, ERC‑3643
- **Cloud & DevOps**: AWS, Docker, Terraform, GitHub Actions, CI/CD pipelines
- **Integrations**: Chainlink, KYC/KYB providers
- **Build, Performance & Distribution**: Vite, Rollup, Webpack
- **Supported Blockchains**: Ethereum, Polygon, Solana, Binance Smart Chain (optional: Avalanche, Arbitrum, Base, Cosmos)

## Quick Start

This app requires the following dependancies. Before continuing, download and install them

### Prerequisites

- Node.js >= 18 [Node.js](https://nodejs.org/en/download)
- [Git](https://git-scm.com/downloads)
- [VScode](https://code.visualstudio.com/download)

---

### Confirm Installation

```bash
node -v
npm -v
git --version
```

## Running the app

### Clone

```
git clone https://bitbucket.org/valnet_tech/arnxpe_tech/src/main/
```

### Install dependencies

```
cd main
npm install
```

> **If you encounter errors while installing modules (Optional)**  
> npm i --legacy-peer-deps or npm i -f

### Start the development server

```
npm start
```

view game at [http://localhost:8080](http://localhost:8080)

## License

MIT License

> **Note**  
> This repository represents an MVP and is under active development.  
> APIs, contracts, and features are subject to change.

