# Multichain Wallet SDK

A comprehensive TypeScript SDK for managing wallets and transactions across multiple blockchain networks. This library provides a unified interface for creating wallets, importing accounts, checking balances, and sending transactions on various blockchains.

## Features

- Support for multiple blockchain networks
- Wallet creation and management
- Mnemonic phrase generation
- Private key import functionality
- Balance checking
- Transaction sending
- Token operations (transfer, approve)
- TypeScript support with full type definitions
- React Native compatible

## Supported Blockchains

- Ethereum (and EVM-compatible networks)
- Solana
- Bitcoin
- Binance Chain
- Ripple (XRP)
- Tron
- Stellar

## Installation

```bash
npm install vipay-multichain-wallet
```

## Import

### ES6 (Recommended)

```javascript
import vipay from 'vipay-multichain-wallet';
```

### ES5

```javascript
const vipay = require('vipay-multichain-wallet');
```

## Common Utilities

### Generate Mnemonic Phrase

Generate a BIP39 mnemonic phrase for wallet creation:

```javascript
const mnemonic = vipay.Common.generateMnemonic();
console.log(mnemonic); // "sea gulp tiger cup zoo ..."
```

## Ethereum

### Available Functions

- Create wallet
- Import wallet from mnemonic phrase
- Import account from private key
- Create master seed
- Create account from root key
- Get ETH balance
- Get token balance
- Get token information
- Send ETH
- Approve token
- Transfer token

### Usage Examples

#### Create Wallet

```javascript
const wallet = await vipay.Ethereum.createWallet({});
console.log(wallet);
// {
//   address: '0x...',
//   privateKey: '0x...',
//   mnemonic: '...'
// }
```

#### Import Wallet from Mnemonic

```javascript
const wallet = await vipay.Ethereum.importWallet({
  mnemonic: 'sea gulp tiger cup zoo ...', // phrase words
});
```

#### Import Account from Private Key

```javascript
const account = await vipay.Ethereum.importAccount({
  privateKey: '0x....' // private key
});
```

#### Get ETH Balance

```javascript
const balance = await vipay.Ethereum.getBalance({
  defaultProviderRpcUrl: 'https://bsc-dataseed1.defibit.io/', // RPC URL
  address: '0x...'
});
```

#### Send ETH

```javascript
const tx = await vipay.Ethereum.sendCoin({
  rpcUrl: 'https://...', // RPC URL
  privateKey: '0x....',
  receiveAddress: '0x...',
  amount: '0.1', // ETH amount
  gasPrice: 'xxx', // transaction gas fee (optional)
  gasLimit: 'xxx', // gas limit (optional)
});
```

#### Token Transfer

```javascript
const tx = await vipay.Ethereum.tokenTransfer({
  rpcUrl: 'https://...', // RPC URL
  privateKey: '0x....',
  receiveAddress: '0x...',
  tokenAddress: '0x...',
  amount: '0.1', // Token amount
  gasPrice: 'xxx', // transaction gas fee (optional)
  gasLimit: 'xxx', // gas limit (optional)
});
```

#### Token Approve

```javascript
const tx = await vipay.Ethereum.tokenApprove({
  rpcUrl: 'https://...', // RPC URL
  privateKey: '0x....',
  receiveAddress: '0x...',
  tokenAddress: '0x...',
  amount: '0.1', // Token amount
  gasPrice: 'xxx', // transaction gas fee (optional)
  gasLimit: 'xxx', // gas limit (optional)
});
```

#### Get Token Balance

```javascript
const balance = await vipay.Ethereum.getTokenBalance({
  tokenAddress: '0x...',
  rpcUrl: 'https://...',
  address: '0x...'
});
```

## Solana

### Available Functions

- Create wallet
- Import wallet from mnemonic phrase
- Import account from private key
- Send SOL
- Transfer token
- Get token information
- Get available token list
- Get balance
- Get transaction details

### Usage Examples

#### Create Wallet

```javascript
const wallet = await vipay.Solana.createWallet({});
```

#### Import Wallet from Mnemonic

```javascript
const wallet = await vipay.Solana.importWallet({
  mnemonic: 'xxx' // mnemonic phrase
});
```

#### Import Account from Private Key

```javascript
const account = await vipay.Solana.importAccount({
  privateKey: 'xxx' // private key
});
```

#### Send SOL

```javascript
const tx = await vipay.Solana.sendCoin({
  rpcUrl: 'https://api.devnet.solana.com', // RPC URL
  privateKey: 'xxx',
  from: 'xxx',
  to: 'xxx',
  amount: 0.1
});
```

#### Transfer Token

```javascript
const tx = await vipay.Solana.transferToken({
  rpcUrl: 'https://api.devnet.solana.com',
  privateKey: 'xxx',
  tokenAddress: 'xxx',
  to: 'xxx',
  amount: 0.1
});
```

#### Get Balance

```javascript
const balance = await vipay.Solana.getBalance({
  rpcUrl: 'https://api.devnet.solana.com',
  address: 'xxx',
  tokenAddress: 'xxx' // optional, for token balance
});
```

#### Get Transaction

```javascript
const transaction = await vipay.Solana.getTransaction({
  rpcUrl: 'https://api.devnet.solana.com',
  hash: 'xxx'
});
```

## Bitcoin

### Available Functions

- Create wallet
- Import wallet from mnemonic phrase
- Import account from private key
- Get balance
- Send BTC

### Usage Examples

#### Create Wallet

```javascript
const wallet = await vipay.Bitcoin.createWallet({
  network: 'mainnet', // or 'testnet'
  derivedPath: 'm/84\'/0\'/0\'/0/0' // optional
});
```

#### Import Wallet from Mnemonic

```javascript
const wallet = await vipay.Bitcoin.importWallet({
  network: 'mainnet', // or 'testnet'
  mnemonic: 'xxx',
  derivedPath: 'm/84\'/0\'/0\'/0/0' // optional
});
```

#### Import Account from Private Key

```javascript
const account = await vipay.Bitcoin.importAccount({
  network: 'mainnet', // or 'testnet'
  privateKey: 'xxx',
  derivedPath: 'm/84\'/0\'/0\'/0/0' // optional
});
```

#### Get Balance

```javascript
const balance = await vipay.Bitcoin.getBalance({
  address: 'xxx'
});
```

#### Send BTC

```javascript
const tx = await vipay.Bitcoin.sendCoin({
  network: 'mainnet',
  senderPrivatekey: 'xxx',
  senderAddress: 'xxx',
  receiveAddress: 'xxx',
  amount: '0.001',
  gasFee: 'xxx' // optional
});
```

## Binance Chain

### Available Functions

- Create wallet
- Import wallet from mnemonic phrase
- Import account from private key
- Get balance
- Send BNB
- Transfer token

### Usage Examples

#### Create Wallet

```javascript
const wallet = vipay.Binance.createWallet();
```

#### Import Wallet from Mnemonic

```javascript
const wallet = vipay.Binance.importWallet({
  mnemonic: 'xxx'
});
```

#### Import Account from Private Key

```javascript
const account = vipay.Binance.importAccount({
  privateKey: 'xxx'
});
```

#### Get Balance

```javascript
const balance = await vipay.Binance.getBalance({
  rpcUrl: 'https://...',
  address: 'xxx',
  network: 'mainnet' // or 'testnet'
});
```

#### Send BNB

```javascript
const tx = await vipay.Binance.sendCion({
  rpcUrl: 'https://...',
  privateKey: 'xxx',
  fromAddress: 'xxx',
  recipientAddress: 'xxx',
  amount: '0.1',
  network: 'mainnet'
});
```

#### Transfer Token

```javascript
const tx = await vipay.Binance.tokenTransfer({
  rpcUrl: 'https://...',
  privateKey: 'xxx',
  fromAddress: 'xxx',
  recipientAddress: 'xxx',
  amount: '0.1',
  network: 'mainnet',
  asset: 'xxx' // token symbol
});
```

## Ripple (XRP)

### Available Functions

- Create wallet
- Import wallet from secret key
- Import account from private key
- Get balance
- Get balances (all assets)
- Send XRP

### Usage Examples

#### Create Wallet

```javascript
const wallet = await vipay.Ripple.createWallet();
```

#### Import Wallet from Secret Key

```javascript
const wallet = await vipay.Ripple.importWallet({
  secretKey: 'xxx'
});
```

#### Import Account from Private Key

```javascript
const account = await vipay.Ripple.importAccount({
  privateKey: 'xxx'
});
```

#### Get Balance

```javascript
const balance = await vipay.Ripple.getBalance({
  address: 'xxx',
  rpcUrl: 'https://...' // optional
});
```

#### Get Balances (All Assets)

```javascript
const balances = await vipay.Ripple.getBalances({
  address: 'xxx',
  rpcUrl: 'https://...' // optional
});
```

#### Send XRP

```javascript
const tx = await vipay.Ripple.sendCoin({
  secretKey: 'xxx',
  senderAddress: 'xxx',
  recipientAddress: 'xxx',
  amount: '0.1',
  rpcUrl: 'https://...' // optional
});
```

## Tron

### Available Functions

- Create wallet
- Import wallet from mnemonic phrase
- Import account from private key
- Get balance
- Send TRX
- Get token information

### Usage Examples

#### Create Wallet

```javascript
const wallet = await vipay.Tron.createWallet();
```

#### Import Wallet from Mnemonic

```javascript
const wallet = await vipay.Tron.importWallet({
  mnemonic: 'xxx',
  nonce: 0 // optional
});
```

#### Import Account from Private Key

```javascript
const account = await vipay.Tron.importAccount({
  privateKey: 'xxx'
});
```

#### Get Balance

```javascript
const balance = await vipay.Tron.getBalance({
  address: 'xxx'
});
```

#### Send TRX

```javascript
const tx = await vipay.Tron.sendCoin({
  privateKey: 'xxx',
  fromAddress: 'xxx',
  toAddress: 'xxx',
  amount: '0.1'
});
```

#### Get Token Information

```javascript
const token = await vipay.Tron.getTokenInfo({
  contractAddress: 'xxx'
});
```

## Stellar

### Available Functions

- Create wallet
- Import wallet from mnemonic phrase
- Import account from private key
- Get balance
- Get balances (all assets)
- Send XLM

### Usage Examples

#### Create Wallet

```javascript
const wallet = await vipay.Stellar.createWallet();
```

#### Import Wallet from Mnemonic

```javascript
const wallet = await vipay.Stellar.importWallet({
  mnemonic: 'xxx'
});
```

#### Import Account from Private Key

```javascript
const account = await vipay.Stellar.importAccount({
  privateKey: 'xxx'
});
```

#### Get Balance

```javascript
const balance = await vipay.Stellar.getBalance({
  publicKey: 'xxx',
  isTestnet: false // optional, default: false
});
```

#### Get Balances (All Assets)

```javascript
const balances = await vipay.Stellar.getBalances({
  publicKey: 'xxx',
  isTestnet: false // optional, default: false
});
```

#### Send XLM

```javascript
const tx = await vipay.Stellar.sendCoin({
  privateKey: 'xxx',
  toAddress: 'xxx',
  amount: '0.1',
  isTestnet: false, // optional, default: false
  activate: false // optional, activate account if needed
});
```

## TypeScript Support

This library is written in TypeScript and includes full type definitions. All functions are properly typed, providing excellent IDE support and type safety.

## React Native Support

The library is compatible with React Native applications. It includes necessary polyfills and browserify configurations for Node.js modules.

## Development

### Build

```bash
npm run build
```

### Test

```bash
npm test
```

### Watch Mode

```bash
npm start
```

## License

ISC

## Repository

https://github.com/cyber-storm-200712/multichain-wallet-sdk

## Notes

- Always keep your private keys and mnemonic phrases secure
- Use testnet networks for development and testing
- Gas prices and limits vary by network and should be adjusted accordingly
- Some functions may require network-specific RPC URLs
- More blockchains and networks will be added in future updates
