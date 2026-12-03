<!-- Banner: add docs/banner.png here -->

<h1 align="center">MicroLend</h1>

<p align="center">Peer-to-peer micro-lending on Ethereum: borrowers request a loan, a scikit-learn risk model scores it with SHAP-backed explanations, and lenders fund the request from their wallet.</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white" />
  <img alt="Flask" src="https://img.shields.io/badge/Flask-3-000000?logo=flask&logoColor=white" />
  <img alt="Solidity" src="https://img.shields.io/badge/Solidity-Hardhat-363636?logo=solidity&logoColor=white" />
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white" />
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-Risk_Model-F7931E?logo=scikitlearn&logoColor=white" />
</p>

## What is MicroLend?

MicroLend is a small lending market: a borrower registers with their financial details, receives an ML risk score with an explanation of which factors drove it, and posts a loan request that a lender can fund through a smart contract. It exists to show a full loop — identity, credit risk, on-chain escrow and repayment — in one application rather than a mock dashboard. Built for the HackWithStack hackathon.

## Screenshots

| Landing page | Loan request |
| --- | --- |
| ![Landing page](docs/screenshots/01-landing.jpg) | ![Loan request](docs/screenshots/02-loan-request.jpg) |

| Borrower dashboard | Lender dashboard |
| --- | --- |
| ![Borrower dashboard](docs/screenshots/03-borrower-dashboard.jpg) | ![Lender dashboard](docs/screenshots/04-lender-dashboard.jpg) |

| AI risk analysis on a loan | Loan details |
| --- | --- |
| ![AI risk analysis](docs/screenshots/05-ai-risk-analysis.jpg) | ![Loan details](docs/screenshots/06-loan-details.jpg) |

## Features

### Implemented

| Area | What it does | Where |
| --- | --- | --- |
| Accounts | Signup/login for borrowers and lenders, Werkzeug password hashing, JWT issuance (HS256) | `backend/app.py` |
| Risk scoring | A `joblib` scikit-learn pipeline (`imputer → scaler → linear model`) scores a borrower 0–100 from age, income, employment length, amount, rate, percent of income and credit length | `backend/app.py`, `backend/ml_model/risk_model (1).pkl` |
| Explainability | SHAP `LinearExplainer` returns per-feature contributions against a mid-range baseline | `POST /api/risk-score` |
| Natural-language explanation | Gemini 2.5 Flash turns the score and SHAP values into a lender-readable summary, when `GEMINI_API_KEY` is set | `POST /api/borrower-risk-explanation` |
| Lending contract | `MicroLending.sol` with OpenZeppelin 5 (ownable, reentrancy guard), escrow, funding and repayment | `contracts/contracts/MicroLending.sol` |
| Wallet UX | MetaMask connection through `ethers` 6, role-based borrower/lender dashboards | `frontend/src/pages/` |
| Profiles | Borrower/lender profile editing backed by MongoDB | `GET`/`PUT /api/user` |

### Status / Roadmap

- **Contract deployment is local only.** `contracts/deploymentInfo.json` records a temporary in-process Hardhat deployment (`hardhatMainnet`, address `0x5FbD…aa3`, dated 2025-11-18) with an explicit note that a long-running node is needed for anything persistent. There is no public testnet or mainnet deployment.
- The risk model is a pre-trained pickle committed to the repo; no training script or evaluation report is included, so its accuracy is not stated here.
- Loan state (funding, repayment history) is read from the chain and from local demo data; there is no indexer syncing on-chain events back into MongoDB.

## Architecture

```
MicroLend/
├─ backend/
│  ├─ app.py                 # Flask API: auth, user, risk score, explanation
│  ├─ ml_model/              # risk_model (1).pkl — sklearn pipeline + SHAP
│  └─ requirements.txt
├─ contracts/
│  ├─ contracts/MicroLending.sol
│  ├─ ignition/ , scripts/ , test/
│  └─ deploymentInfo.json
├─ frontend/
│  └─ src/pages/             # Landing, Signup, Login, Onboarding, dashboards,
│                            # LoanRequest, LoanDetails, Profile, MetaMaskTest
├─ screenshots/              # original PNG captures
└─ MDs/                      # design notes (explainable AI, MetaMask guide)
```

```mermaid
flowchart LR
    U[React + MetaMask] -->|JWT| B[Flask API]
    B --> M[(MongoDB Atlas)]
    B -->|features| P[sklearn pipeline]
    P --> S[SHAP values]
    S --> G[Gemini 2.5 Flash]
    U -->|fund / repay| C[MicroLending.sol]
    C --> N[Hardhat node]
```

## Tech stack

| Layer | Choice |
| --- | --- |
| Frontend | React 18, Vite, Tailwind CSS, react-router 6, ethers 6, Recharts, lucide-react |
| Backend | Flask 3, flask-cors, pymongo, PyJWT, Werkzeug security |
| ML | scikit-learn pipeline via joblib, SHAP `LinearExplainer`, NumPy |
| Explanation LLM | Google Gemini 2.5 Flash (`google-generativeai`) |
| Chain | Solidity + Hardhat 2.22, OpenZeppelin Contracts 5 |
| Data | MongoDB Atlas |

## Setup

### Prerequisites

- Node.js 18+ and npm
- Python 3.10+
- A MongoDB Atlas connection string (or a local MongoDB)
- MetaMask in the browser, and a local Hardhat node for contract work

### Install

```bash
git clone https://github.com/ArshvirSk/MicroLend.git
cd MicroLend
```

```powershell
git clone https://github.com/ArshvirSk/MicroLend.git
Set-Location MicroLend
```

Backend:

```bash
cd backend
python -m venv .venv
.venv/Scripts/activate        # Windows; source .venv/bin/activate elsewhere
pip install -r requirements.txt
python app.py                 # Flask API on http://localhost:5000
```

Contracts and frontend:

```bash
cd contracts && npm install && npx hardhat node     # terminal 1
cd contracts && npx hardhat ignition deploy ./ignition/modules/*.js   # terminal 2

cd frontend && npm install
cp .env.example .env          # Windows: copy .env.example .env
npm run dev
```

### Environment variables

Backend (set in the shell or a local `.env` next to `app.py`):

| Variable | Purpose |
| --- | --- |
| `MONGODB_URI` | MongoDB Atlas connection string |
| `SECRET_KEY` | JWT signing key |
| `GEMINI_API_KEY` | Optional; enables the natural-language risk explanations |

Frontend `.env`:

| Variable | Purpose |
| --- | --- |
| `VITE_API_URL` | Backend base URL (default `http://localhost:5000`) |

## API reference

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Service health and model status |
| POST | `/api/signup` | Register a borrower or lender |
| POST | `/api/login` | Authenticate, returns a JWT |
| GET | `/api/user` | Current user profile |
| PUT | `/api/user` | Update profile and financial details |
| POST | `/api/risk-score` | Risk score plus SHAP feature contributions |
| POST | `/api/borrower-risk-explanation` | Gemini summary of a risk assessment |

## Team

Built for HackWithStack by Team MicroLend — Arshvir Singh Kalsi ([@ArshvirSk](https://github.com/ArshvirSk)).

## License

No license file is present in this repository.

---

Built by [Arshvir Singh Kalsi](https://github.com/ArshvirSk)
