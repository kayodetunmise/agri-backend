# AgriChain Backend (Blockchain Supply Chain)

This repository contains the smart contracts and backend logic for the **Blockchain Integrated Agricultural Supply Chain System for Ensuring Food Safety and Traceability**.

## Features
- Product registration and tracking
- Role-based access control (Farmer, Distributor, Retailer, Customer)
- Smart contract deployment via Hardhat
- IPFS integration for data storage
- Sepolia testnet deployment

## Tech Stack
- Solidity
- Hardhat
- Node.js / Express.js
- Infura / Alchemy
- MetaMask

## Setup
1. Clone the repo
2. Run `npm install`
3. Add your `.env` file with your Infura key and private key
4. Run `npx hardhat compile`
5. Deploy using `npx hardhat run scripts/deploy.js --network sepolia`
