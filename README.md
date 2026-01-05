# MyToken (MTK)

## Overview
MyToken is a simple ERC-20 compatible cryptocurrency token built on the Ethereum blockchain using Solidity.
This project is designed as a beginner-friendly introduction to smart contracts, token standards, and the Ethereum ecosystem.

The token was created and tested using Remix IDE and follows the ERC-20 standard, which is the most widely used token standard on Ethereum.

---

## What is an ERC-20 Token?
ERC-20 is a technical standard used for smart contracts on the Ethereum blockchain.
It defines a common set of rules and functions that all tokens must follow so that they can work seamlessly with wallets, exchanges, and other smart contracts.

ERC-20 tokens support:
- Tracking balances
- Transferring tokens between users
- Allowing third parties to spend tokens using an allowance mechanism
- Emitting events for transparency

---

## Token Details
- **Token Name:** MyToken
- **Token Symbol:** MTK
- **Decimals:** 18
- **Total Supply:** 1,000,000 MTK  
  (represented as `1000000000000000000000000` including decimals)

All tokens are minted and assigned to the contract creator during deployment.

---

## Implemented Features
- ERC-20 standard implementation
- Transfer tokens between addresses
- Approve another address to spend tokens
- Delegated transfers using `transferFrom`
- Balance tracking using `balanceOf`
- Allowance tracking using `allowance`
- Event emission (`Transfer` and `Approval`)
- Input validation (zero address and sufficient balance checks)

---

## Smart Contract Functions

### transfer
Transfers tokens from the caller to another address.

**Example:**
```solidity
transfer(address to, uint256 amount)
```

### approve

Allows a spender to use tokens on behalf of the token owner.

**Example:**
```
approve(address spender, uint256 amount)
```

### transferFrom

Allows an approved spender to transfer tokens from one address to another.

**Example:**
```
transferFrom(address from, address to, uint256 amount)
```

### balanceOf

Returns the token balance of a specific address.

**Example:**
```
balanceOf(address account)
```

### allowance

Returns the remaining number of tokens that a spender is allowed to use.

**Example:**
```
allowance(address owner, address spender)
```

---

## Deployment Instructions (Using Remix IDE)

1. Open Remix IDE: https://remix.ethereum.org/

2. Create a new file named MyToken.sol inside the contracts folder

3. Paste the smart contract code into the file

4. Select Solidity compiler version 0.8.x

5. Compile the contract and ensure there are no errors

6. Open Deploy & Run Transactions

7. Select Remix VM (Osaka) as the environment

8. Enter the initial supply in the constructor:
    ```
    1000000000000000000000000
    ```

9. Click Deploy

10. The contract will appear under Deployed Contracts

---

## Testing Scenarios Executed

The following tests were successfully performed in Remix IDE:

### 1. Compilation Test

- Contract compiled successfully using Solidity 0.8.x

- No errors or warnings

### 2. Deployment Test

- Contract deployed using Remix VM

- Initial supply correctly assigned to the deployer

### 3. Token Metadata Verification

- Verified token name, symbol, decimals, and total supply

### 4. Transfer Test

- Transferred 1 token from Account A to Account B

- Balances updated correctly

- Transfer event emitted

### 5. Approve Test

- Approved Account B to spend 2 tokens from Account A

- Approval event emitted

### 6. transferFrom Test

- Switched to Account B

- Used transferFrom to send 1 token from Account A to Account C

- Allowance reduced correctly

- Transfer event emitted

All tests completed successfully.

---

## What I Learned from This Project

- Basics of Ethereum smart contracts

- Writing Solidity code using version 0.8.x

- Understanding the ERC-20 token standard

- How token balances and allowances work

- How delegated transfers (approve and transferFrom) function

- Using Remix IDE for compilation, deployment, and testing

- Importance of events and input validation in smart contracts

---

## Conclusion

This project helped me understand how ERC-20 tokens work internally and provided hands-on experience with smart contract development.
It serves as a strong foundation for building more advanced blockchain applications in the future.
