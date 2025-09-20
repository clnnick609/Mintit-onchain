A compact, production-minded NFT minting stack for the **Mintit** collection.

## Structure
- contracts/
  - MintitNFT.sol
  - MintitSale.sol
- scripts/
  - deploy.js
- frontend/
  - src/App.jsx
- test/
  - mintit.test.js
- hardhat.config.js
- package.json
- .env.example

## Quickstart

```bash
npm install
cp .env.example .env
npx hardhat compile
npx hardhat test
npx hardhat run --network localhost scripts/deploy.js
