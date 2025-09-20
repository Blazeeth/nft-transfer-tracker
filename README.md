# 🎨 Azuki NFT Transfer Tracker

Find the last transfer transaction of Azuki NFT collection using Ethers.js.

## 🚀 Quick Start

```bash
# Clone Repo
git clone https://github.com/Blazeeth/nft-transfer-tracker.git

# Install dependencies
npm install

# Run the tracker
npm start
```

## 📋 What it does

1. Connects to Ethereum mainnet
2. Queries Azuki NFT contract for Transfer events
3. Finds the most recent transfer
4. Displays NFT ID and Etherscan link

## 🛠️ Technical Details

- **Contract**: Azuki NFT (0xED5AF388653567Af2F388E6224dC7C4b3241C544)
- **Library**: Ethers.js v6
- **Network**: Ethereum Mainnet
- **Standard**: ERC721A

## 📊 Output

The script outputs:
- NFT ID of the last transferred token
- Transaction hash
- Etherscan verification link
- Transfer details (from/to addresses, block info)
