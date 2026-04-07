# Crypto Arc Runner

A blockchain-based arcade runner game built for the **Game Oasis Hackathon**, using the Matic (Polygon) network for in-game token wagering.

Players bet ERC20 tokens against the house. Win the run, earn tokens. Lose, and the house collects. All transfers are handled via the Matic sidechain for fast, low-fee transactions.

---

## Tech Stack

- **Game Engine**: Unity3D 2019.2.8f1
- **Blockchain**: Matic Network (Polygon) + Ethereum Ropsten testnet
- **Backend**: Node.js + Express
- **Wallet**: MetaMask
- **Token Bridge**: Matic.js (Plasma bridge)

---

## Architecture

```
[ Unity Game ] <──HTTP──> [ Node.js Backend ] <──maticjs──> [ Matic Network ]
                                                                    │
                                                          [ Ethereum Ropsten ]
```

The backend acts as a trusted intermediary that signs and submits transactions on behalf of the player and the house. Game outcome is reported by the Unity client and processed server-side.

---

## Prerequisites

- Node.js v8 or above
- Unity3D 2019.2.8f1
- MetaMask browser extension
- Two MetaMask accounts connected to both Ropsten and Matic testnet
  - Account 1: Player account
  - Account 2: House/company account

Setup guide for Matic testnet: https://docs.matic.network/getting-started/

---

## Backend Setup

1. Navigate to the backend folder:
   ```bash
   cd Backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Copy the environment template and fill in your values:
   ```bash
   cp .env.example .env
   ```

4. Edit `.env` with your wallet addresses, private keys, and Infura project ID.
   > **Never commit your `.env` file. It contains private keys.**

5. Start the server:
   ```bash
   # Development (with auto-reload)
   npm run dev

   # Production
   npm start
   ```

   Server runs on `http://localhost:5000` by default.

---

## Unity Setup

1. Download the Unity project from:
   https://drive.google.com/drive/u/0/folders/1rqkkt8a_WyoSgsDaoLeGmg_GEqfl2wVW

2. Open in Unity 2019.2.8f1

3. In `BteMatchScript.cs` and `GameManager1.cs`:
   - Update `WEB_URL` to point to your running backend (e.g. `http://localhost:5000`)
   - Update the player wallet address

4. Build the project and run the executable

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/ropstenToMatic` | Deposit ERC20 tokens from Ropsten to Matic |
| POST | `/maticToMatic` | Transfer tokens on Matic (player ↔ house) |
| GET | `/maticToRopsten` | Withdraw tokens back to Ropsten (7-day challenge period) |
| POST | `/checkBalance` | Check ERC20 balance for an address |

---

## Screenshots

![Gameplay 1](Game%20Screenshots/Capture.PNG)
![Gameplay 2](Game%20Screenshots/Capture1.PNG)
![Gameplay 3](Game%20Screenshots/Capture2.PNG)
![Gameplay 4](Game%20Screenshots/Capture35.PNG)

---

## Known Limitations

- Game outcome is reported client-side (Unity) with no on-chain verification — not cheat-proof
- Uses deprecated Matic testnet2 endpoints; would need updating for current Polygon network
- No authentication on API endpoints
- Single-server architecture with shared mutable state (not suitable for concurrent users at scale)

---

## License

MIT
