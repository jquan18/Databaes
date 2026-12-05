# Databaes — Trust Blockchain, Not Server

**Enterprise permissioned document-sharing system combining Hyperledger Fabric, IPFS, AES-256-CBC encryption, and Shamir Secret Sharing so no single server or administrator can unilaterally decrypt or alter shared records.**

[![GodamLah 2025](https://img.shields.io/badge/GodamLah_2025-2nd_Place_%2F_1st_Runner--Up-silver)](https://www.dagangnews.com/article/terkini/mahasiswa-tempatan-mencipta-rumusan-inovatif-di-godamlah-hackathon-anjuran-datasonic-46929)
[![Finalists](https://img.shields.io/badge/Finalists-10_of_557_Entrants-blue)](https://www.thestar.com.my/news/education/2025/02/23/winning-the-fight-against-phishing)
[![Prize](https://img.shields.io/badge/Prize-RM2%2C000-green)](https://www.dagangnews.com/article/terkini/mahasiswa-tempatan-mencipta-rumusan-inovatif-di-godamlah-hackathon-anjuran-datasonic-46929)
[![Hyperledger Fabric](https://img.shields.io/badge/Blockchain-Hyperledger_Fabric_2.x-2F3134)](https://www.hyperledger.org/projects/fabric)
[![IPFS](https://img.shields.io/badge/Storage-IPFS_Kubo-65C2CB)](https://ipfs.tech/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> Built by **Team Databaes** for **GodamLah by Datasonic / NexG Berhad 2025** — awarded **2nd Place (1st Runner-Up)** out of 557 entrants (10 finalist teams, RM2,000).

---

## Architecture

```mermaid
flowchart LR
    Client["Web Client (frontend/index.html, script.js)"] -->|"REST + JWT Bearer (POST /api/auth, /api/files)"| API["Express API Gateway (server/app.js, routes.js)"]

    API -->|"Credential Check (bcrypt + JWT)"| Auth["Auth Controller (authController.js, authMiddleware.js)"]
    Auth -->|"X.509 CA Enrollment"| Wallet["Fabric CA Wallet (registerUserWallet.js)"]
    Auth -->|"User Records"| LowDB["LowDB Store (server/services/db.js)"]

    API -->|"Upload / Download Flow"| FileCtrl["File Controller (fileController.js)"]
    FileCtrl -->|"1. AES-256-CBC + 16B IV"| Enc["Encryption Service (encryptionService.js)"]
    FileCtrl -->|"2. k-of-n Key Split / Combine"| SSS["Shamir Secret Sharing (secret-sharing/shamir.js)"]
    FileCtrl -->|"3. Encrypted Payload"| IPFS["IPFS Kubo RPC (ipfs/ipfsClient.mjs, ipfsService.js)"]
    FileCtrl -->|"4. Metadata + Key Shares"| Fabric["Fabric Gateway (server/services/fabricService.js)"]

    Fabric -->|"Invoke / Query"| CC["Chaincode (FileAssetContract, KeyAssetContract)"]
    CC -->|"Immutable World State + Tx History"| Ledger["Hyperledger Fabric Channel (blockchain/test-network)"]
```

---

## Problem -> Solution -> Key Engineering Decisions

### Problem
Cross-organization document exchange in healthcare, government, financial services, and enterprise IP workflows requires strict access control and tamper-evident auditability. Traditional centralized document servers concentrate storage, access lists, and decryption keys under a single operator—creating a single point of compromise and insider risk.

### Solution
Databaes separates storage, key governance, and auditability across three planes:
1. **Off-Chain Encrypted Storage (`server/services/encryptionService.js`, `ipfs/ipfsClient.mjs`)**: Files are encrypted with a freshly generated 256-bit AES-CBC key and random 16-byte IV before being pinned to IPFS via Kubo RPC, so plaintext never touches IPFS nodes or the blockchain ledger.
2. **Threshold Key Governance (`secret-sharing/shamir.js`)**: Each file's symmetric key is split into `n` shares with a `k`-of-`n` reconstruction threshold (default `3-of-5`, configurable via `SSS_TOTAL_SHARES` and `SSS_THRESHOLD`) using `secrets.js-grempe`. Decryption in `GET /api/files/:fileId` requires assembling at least `k` shares.
3. **Permissioned Ledger & Chain of Custody (`blockchain/chaincode/src/`)**: `FileAssetContract` records `fileId`, `fileName`, `mimeType`, `ipfsCID`, `ownerID`, `accessUserList`, `version`, and timestamps on Hyperledger Fabric, while `KeyAssetContract` tracks key-share ownership and `GetFileAssetHistory` / `GetKeyAssetHistory` expose full transaction provenance.

### Key Engineering Decisions & Tradeoffs
- **Content-addressed off-chain payloads vs. on-chain binary storage**: Storing encrypted blobs on IPFS and anchoring only the `ipfsCID` and access metadata on Hyperledger Fabric prevents ledger bloat and preserves peer endorsement throughput.
- **Per-file AES-256-CBC + Shamir Secret Sharing vs. per-recipient re-encryption**: Splitting a single symmetric key into `k-of-n` shares avoids re-encrypting large files when membership changes. As a hackathon prototype tradeoff, `encryptionService.js` uses `aes-256-cbc`; production hardening would upgrade to authenticated encryption (`aes-256-gcm`).
- **Consortium X.509 identities + JWT API gateway**: `server/scripts/enrollAdmin.cjs` and `registerUserWallet.js` enroll users against Fabric CA (`ca.org1.example.com`) into `server/wallet/`, pairing consortium MSP identity with JWT (`authMiddleware.js`) and `bcrypt` password verification.
- **LowDB user directory for rapid delivery**: After passing the preliminary round on a Figma prototype, the working codebase was built in two days using LowDB (`server/services/db.js`) for local user storage. Note that `server/services/db.js` currently references a local development path and would be swapped for a managed database in multi-node deployments.

---

## Project Structure

```text
Databaes/
├── blockchain/
│   ├── chaincode/
│   │   ├── index.js                      # Chaincode contract exports
│   │   └── src/
│   │       ├── fileAssetContract.js      # File CRUD, access lists, ownership transfer, history
│   │       └── keyAssetContract.js       # Distributed key asset lifecycle & history
│   ├── config/                           # Fabric configtx.yaml, core.yaml, orderer.yaml
│   └── test-network/                     # Local Fabric test-network scripts (up.sh, deployCC.sh, down.sh)
├── data/
│   └── db.json                           # Default LowDB seed
├── frontend/
│   ├── index.html                        # Bootstrap 5 UI (Register, Login, Upload, Download)
│   ├── script.js                         # REST API client & Shamir share download flow
│   └── style.css                         # Frontend styling
├── ipfs/
│   ├── ipfsClient.mjs                    # Kubo RPC client configuration
│   └── package.json
├── secret-sharing/
│   ├── shamir.js                         # splitSecret / combineShares via secrets.js-grempe
│   └── package.json
├── server/
│   ├── app.js                            # Express entry point
│   ├── routes.js                         # /api/auth/* and /api/files/* route definitions
│   ├── controllers/
│   │   ├── authController.js             # User registration (bcrypt + Fabric CA) & JWT login
│   │   └── fileController.js             # Encrypt -> SSS split -> IPFS add -> Fabric asset commit
│   ├── middleware/
│   │   ├── authMiddleware.js             # Bearer JWT verification
│   │   └── errorHandler.js               # Express error middleware
│   ├── network/                          # Fabric connection profiles (connection.json, connection-org2.json)
│   ├── scripts/                          # CA enrollment helpers (enrollAdmin.cjs, enrollUser.js, registerUserWallet.js)
│   ├── services/                         # encryptionService.js, fabricService.js, ipfsService.js, db.js
│   └── package.json
├── .env.example                          # Environment variable template
└── LICENSE
```

---

## Quick Start & Local Setup

### Prerequisites
- **Node.js** >= 18.x
- **Docker** >= 20.10 & **Docker Compose** >= 2.0
- **Hyperledger Fabric 2.x** binaries (`peer`, `orderer`, `fabric-ca-client`)
- **IPFS (Kubo)** daemon

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/jquan18/Databaes.git
cd Databaes

# Install Node.js dependencies for each module
(cd ipfs && npm install)
(cd secret-sharing && npm install)
(cd server && npm install)
(cd server/scripts && npm install)
(cd blockchain/chaincode && npm install)
```

### 2. Configure Environment Variables

Copy `.env.example` into `server/.env` (loaded by `dotenv` when running inside `server/`):

```bash
cp .env.example server/.env
```

| Variable | Default | Description |
|---|---|---|
| `PORT` | `3000` | Express server port (`server/app.js`) |
| `JWT_SECRET` | *(required)* | Secret key for signing/verifying JWT tokens (`authController.js`, `authMiddleware.js`) |
| `FABRIC_CONNECTION_PATH` | `server/network/connection.json` | Path to Fabric connection profile (`server/services/fabricService.js`) |
| `SSS_TOTAL_SHARES` | `5` | Total Shamir key shares generated per file (`fileController.js`) |
| `SSS_THRESHOLD` | `3` | Minimum shares required to reconstruct the decryption key (`fileController.js`) |
| `IPFS_HOST` | `localhost` | IPFS Kubo RPC host (`ipfs/ipfsClient.mjs`) |
| `IPFS_PORT` | `5001` | IPFS Kubo RPC port (`ipfs/ipfsClient.mjs`) |
| `IPFS_PROTOCOL` | `http` | IPFS Kubo RPC protocol (`ipfs/ipfsClient.mjs`) |

### 3. Start Infrastructure & Backend

```bash
# 1. Start Hyperledger Fabric test network & deploy chaincode
cd blockchain/test-network
./up.sh
cd ../..

# 2. Start local IPFS daemon (in a separate terminal)
ipfs init
ipfs daemon

# 3. Enroll Fabric CA admin and start the Express server
cd server
node scripts/enrollAdmin.cjs
node app.js
```

### 4. Launch Frontend

Serve the static `frontend/` directory (e.g., via `npx serve frontend` or opening `frontend/index.html`) and point requests to the Express API (`http://localhost:3000/api`).

---

## Team & Credits

- **[Chin Jun Quan](https://github.com/jquan18)** — Backend engineering (Hyperledger Fabric, IPFS, & storage/crypto pipeline)
- **[Colin Woon](https://github.com/colin-woon)** — Team Databaes
- **[Cody Liew](https://github.com/codyy6)** — Team Databaes

**Competition:** GodamLah by Datasonic / NexG Berhad 2025 — 2nd Place (1st Runner-Up), 10 finalist teams from 557 entrants, RM2,000.
