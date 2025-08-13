# Woofing BNB Game DApp

Woofing BNB Game is a decentralized application (DApp) built on the Binance Smart Chain (BSC) that allows users to participate in a betting game. Players bet 0.01 BNB per round, with a maximum of 10 players per round. A random winner receives 0.08 BNB, losers get 10 BAME tokens each, and 0.02 BNB goes to the game vault. The DApp features a retro, Matrix-inspired interface with real-time updates.

## Features
- **Connect Wallet**: Integrates with MetaMask for BSC (chain ID: 56).
- **Place Bets**: Bet 0.01 BNB to join a round (1 bet per player per round).
- **Real-Time Updates**: Displays current round, bets, user position, and BAME balance.
- **Round History**: Shows the last 10 completed rounds with winners and winning numbers.
- **Responsive Design**: Mobile-friendly with a retro, green-on-black aesthetic.
- **Gas Optimization**: Warns users to increase gas (50%) when placing the 10th bet to settle rounds.

## Smart Contract
- **Contract Address**: `0x7E0d5B28dBff882357bF707921f6d1e8Ca57E3B5`
- **Network**: Binance Smart Chain (BSC)
- **Token**: BAME (Woofing BNB Game token)
- **Verified on**: [BscScan](https://bscscan.com/address/0x7E0d5B28dBff882357bF707921f6d1e8Ca57E3B5)
- **Key Details**:
  - Bet Amount: 0.01 BNB
  - Winner Reward: 0.08 BNB
  - Loser Reward: 10 BAME
  - Owner Reward: 0.02 BNB per round
  - Max Bets per Round: 10
  - Max Supply: 1,000,000,000 BAME

## Prerequisites
- [MetaMask](https://metamask.io) installed in your browser.
- BNB in your wallet for gas fees and betting.
- A local server (e.g., `npx serve`) to run the DApp locally.

## Installation
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/your-username/woofing-bnb-game.git
   cd woofing-bnb-game
