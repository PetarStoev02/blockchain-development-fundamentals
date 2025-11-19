# Blockchain Development Fundamentals (SoftUni · Nov 2024)

This repository aggregates every assignment, lab, and exam prep project from the SoftUni **Blockchain Development Fundamentals** track. Each top-level folder is a self-contained Hardhat (or Solidity-only) project that targets a specific topic—ranging from Solidity syntax warm‑ups through full decentralized app deployments.

## What You’ll Find

- 📚 **Course Homeworks** – Guided exercises on Solidity basics (`Homework - Ethereum and Smart Contracts/`, `Homework - Digital Library/`, etc.).
- 🧪 **Testing Suites** – Hardhat projects focused on writing unit tests and automation (`Homework - Testing Smart Contracts/`).
- 🛠 **Tooling Labs** – Experiments with libraries, scripts, and artifacts (`Homework - Libaries and Tools/`, `Homework - Hardhat and Blockchain Interactions/`).
- 🧾 **Exam Prep & Regular Exam** – Larger, end-to-end dApps (auctions, token sales, etc.) with deployment tasks and tests (`Exam Prep/`, `Full App/`, `Regular Exam/`).

## Prerequisites

- Node.js ≥ 18 and npm ≥ 9
- Git
- A local Ethereum wallet (MetaMask or similar) if you plan to deploy to public testnets
- Optional: An RPC endpoint (Alchemy, Infura) for live network testing

## Repository Layout

| Folder | Focus | Notes |
| ------ | ----- | ----- |
| `Exam Prep/` | Auction house workflow | Contracts, Hardhat tasks, and tests mirroring mock exam requirements. |
| `Full App/` | Crowdsale dApp | ERC20 token + sale contract, deployment scripts, tests. |
| `Homework - Asset Factory/` | Standalone Solidity exercise | Single `app.sol`. |
| `Homework - Digital Library/` | Structs, mappings, and access control practice | Single `app.sol`. |
| `Homework - Ethereum and Smart Contracts/` | Intro algorithms in Solidity | Multiple utility contracts (calculator, payroll, voting). |
| `Homework - Hardhat and Blockchain Interactions/` | Scripts + Hardhat basics | Includes deployment and interaction scripts. |
| `Homework - Libaries and Tools/` | Working with Hardhat artifacts | Contains compiled artifacts for reference. |
| `Homework - Testing Smart Contracts/` | Testing-first mindset | Multiple test files plus contracts. |
| `Regular Exam/` | Comprehensive exam project | Uses TypeScript config, includes deployment ignition modules and license. |

> Each Hardhat project has its own `package.json`, `hardhat.config.*`, `tasks/`, `test/`, and sometimes `ignition/` modules. Work inside one directory at a time to keep dependencies isolated.

## Getting Started

1. **Clone the repo**
   ```bash
   git clone <repo-url>
   cd Blockchain-Development-Fundamentals
   ```
2. **Choose a project**
   ```bash
   cd "Exam Prep"
   ```
3. **Install dependencies**
   ```bash
   npm install
   ```
4. **Configure environment (optional)**
   - If deploying to a live network, create a `.env` with keys such as `PRIVATE_KEY`, `ALCHEMY_API_KEY`, etc., and load it in `hardhat.config.js/ts`.
5. **Run the usual Hardhat workflow**
   ```bash
   npx hardhat compile
   npx hardhat test
   npx hardhat run scripts/deploy.js --network sepolia
   ```

## Common Commands

- `npx hardhat compile` – Compile Solidity contracts.
- `npx hardhat test` – Execute the project’s unit tests (Mocha/Chai).
- `npx hardhat run scripts/<file>.js --network localhost` – Execute deployment or interaction scripts.
- `npx hardhat node` – Launch a local Hardhat network; pair with `npx hardhat run --network localhost`.
- `npx hardhat ignition deploy ignition/modules/<module>.js` – Deploy via Hardhat Ignition when available.

## Tips for Working Across Projects

- **Node modules per project**: Install dependencies separately inside each folder to avoid version conflicts.
- **Solidity version alignment**: Check each `hardhat.config.*` for the expected `solidity` version before importing code between folders.
- **Artifacts**: Compiled outputs live under each project’s `artifacts/` directory; the shared `Homework - Libaries and Tools/artifacts/` folder is intentionally committed for inspection.
- **Testing focus**: Projects in the `Homework - Testing Smart Contracts/` folder demonstrate best practices—use them as references when expanding other solutions.

## Contributing & Extensions

Although this repo mirrors course deliverables, you can continue iterating:

- Add Hardhat scripts to automate repetitive grading/deployment steps.
- Extend tests with edge cases (reentrancy, overflow, access control).
- Port Solidity-only assignments into Hardhat projects for easier testing.

## Licensing

Some sub-projects (e.g., `Regular Exam/`) include their own license files. Unless otherwise stated, treat the code as educational material for personal study. Add a root-level license if you plan to distribute or open-source derivatives.
