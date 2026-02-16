# ERC20 Token

Simple ERC20 token smart contract built with Solidity and Hardhat.

## Features

- ✅ ERC20 standard implementation
- ✅ Initial supply minted on deployment
- ✅ Owner can mint new tokens
- ✅ Users can burn their own tokens
- ✅ Full test coverage

## Tech Stack

- Solidity ^0.8.20
- Hardhat
- OpenZeppelin Contracts
- ethers.js
- Mocha & Chai (testing)

## Installation
```bash
npm install
```

## Run Tests
```bash
npx hardhat test
```

## Deploy (local)
```bash
npx hardhat run scripts/deploy.js
```

## Contract Details

- **Name:** MyToken
- **Symbol:** MTK
- **Decimals:** 18
- **Initial Supply:** 1,000,000 MTK

## Functions

- `mint(address to, uint256 amount)` - Owner only
- `burn(uint256 amount)` - Anyone can burn their tokens
- Standard ERC20 functions (transfer, approve, etc.)

## License

MIT