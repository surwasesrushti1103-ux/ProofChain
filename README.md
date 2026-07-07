# PromptBazaar — Decentralized AI Prompt NFT Marketplace

PromptBazaar is a futuristic AI + Web3 platform where creators can upload, quality-score, optimize, and mint their AI prompt templates as NFTs on the Polygon blockchain. Collector transactions trigger automatic EIP-2981 royalty payments back to the original creator.

The codebase features a **Dual Mode Engine**:
- **Live Mode**: Hooks up real MetaMask logins, Polygon Smart Contracts, and Supabase Database clusters.
- **Demo Mode (Fallback)**: Automatically active if environment settings are omitted. It simulates IPFS serialization, blockchain logs, wallet links, and database storage directly inside the browser using `localStorage`, enabling full end-to-end testing immediately.

---

## 🏗 Technology Stack

- **Frontend Core**: Next.js 14 (App Router) + TypeScript + Tailwind CSS
- **Animations & Styling**: Framer Motion + Lucide React + Glassmorphism Variables
- **Blockchain Layer**: Solidity Smart Contracts + Hardhat + Ethers.js
- **Database / API Layer**: Supabase PostgreSQL + Auth Providers
- **Metadata Management**: Decoupled IPFS Hashing Nodes

---

## 📂 Project Structure

```
ProofChain/ (Root Next.js Application)
├── src/
│   ├── app/                # App Router viewports (marketplace, upload, dashboard, wallet, admin)
│   ├── components/         # Global header, custom canvas particles, footer, and notifications
│   ├── context/            # AppContext linking MetaMask addresses and database CRUD actions
│   ├── services/           # AI Scorer analytics rules and browser mock DB syncing
│   ├── styles/             # Global CSS containing glass panels and glowing overlay grids
│   └── types/              # TypeScript interfaces representing platform models
├── hardhat/                # Blockchain Environment subfolder
│   ├── contracts/          # Solidity files (PromptNFT.sol implementing EIP-2981 royalties)
│   ├── scripts/            # Deployment and smart contract deploy tools
│   ├── test/               # TypeScript unit test coverage files
│   ├── hardhat.config.ts   # Solidity compiler setup (targeting Cancun EVM)
│   └── tsconfig.json       # CommonJS compile declarations for ts-node
├── supabase/
│   └── schema.sql          # DB schema tables for users, prompts, transactions, and scores
├── .env.local.example      # Example environment variables listing
├── tailwind.config.ts      # CSS color mapping & grid overlays configurations
└── package.json            # Root dependency details (Next.js, Recharts, Ethers)
```

---

## 🚀 Getting Started

### 1. Prerequisite Installations
From the workspace root directory, run `npm install` to download dependencies for the Next.js app:
```bash
npm install
```

To install compiling modules for smart contracts, enter the `hardhat/` subfolder and run:
```bash
cd hardhat
npm install
```

*(Note: These packages have already been installed for you inside this workspace).*

### 2. Compile & Test Smart Contracts
Move into the `hardhat/` subfolder to compile the contracts:
```bash
cd hardhat
npx hardhat compile
```

Run the blockchain test suite (validating mint processes, listings, pricing updates, and EIP-2981 royalty calculations):
```bash
npx hardhat test
```

### 3. Run the Next.js Application
To start the Next.js local development server, run the following command at the root of the workspace:
```bash
npm run dev
```

Open your browser and navigate to [http://localhost:3000](http://localhost:3000). The app will run in **Demo Mode** out-of-the-box, allowing you to walk through the entire flow:
1. Connect a simulated wallet on the home screen.
2. Formulate a prompt in the upload wizard (e.g. using Claude or GPT).
3. View real-time AI scoring, optimization feedback, and apply structures.
4. Execute simulated IPFS deployments and Polygon contract minting logs.
5. List and buy prompt NFTs in the catalog.
6. Verify creator revenues, volume, and royalty earnings on your Dashboard!

### 4. Deploying to Live Networks
1. Create a `.env.local` file using the keys outlined in `.env.local.example`.
2. Connect your Supabase cluster by adding the `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
3. Create a private key file/config in your Hardhat network config and deploy contracts:
   ```bash
   npx hardhat run scripts/deploy.ts --network <your-network>
   ```
4. Copy the deployed address and insert it as `NEXT_PUBLIC_CONTRACT_ADDRESS` to activate Live Mode.
