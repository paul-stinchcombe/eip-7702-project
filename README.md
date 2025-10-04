# EIP-7702 Implementation: BatchCallAndSponsor

This project demonstrates an implementation of [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702), showcasing how Externally Owned Accounts (EOAs) can temporarily upgrade to smart contracts. The implementation focuses on batch transaction execution with optional transaction sponsorship.

## Overview

The `BatchCallAndSponsor` contract serves as an educational example of how EOAs can delegate their execution to a smart contract implementation while maintaining security through signature verification and nonce management.

### Key Features

-   **Batch Transaction Execution**: Execute multiple transactions in a single operation
-   **Transaction Sponsorship**: Allow other accounts to pay for gas fees while executing transactions
-   **Signature Verification**: Ensure only authorized transactions are executed
-   **Replay Protection**: Prevent transaction replay attacks using nonce management
-   **Direct Execution**: Support for direct execution by the smart account itself

## How It Works

### 1. Account Delegation

When an EOA wants to use the advanced features of this contract:

1. The EOA signs a delegation allowing the `BatchCallAndSponsor` implementation to execute transactions on its behalf
2. The delegation is attached to the transaction, temporarily upgrading the EOA to a smart contract
3. The account can now execute batched transactions either directly or through sponsors

### 2. Execution Methods

The contract supports two execution paths:

#### Direct Execution

```solidity
function execute(Call[] calldata calls) external payable
```

-   Called by the smart account itself
-   No signature required
-   Useful for direct interaction with the contract

#### Sponsored Execution

```solidity
function execute(Call[] calldata calls, bytes calldata signature) external payable
```

-   Can be called by any address (sponsor)
-   Requires a valid signature from the account owner
-   Enables gas fee sponsorship by third parties

### 3. Security Features

-   **Signature Verification**: Each sponsored execution requires a valid signature from the account owner
-   **Nonce Management**: Prevents replay attacks by including a nonce in the signed message
-   **Authority Checks**: Direct execution is only allowed by the account itself

## Project Structure

```
├── src/
│   └── BatchCallAndSponsor.sol    # Main contract implementation
├── test/
│   └── BatchCallAndSponsor.t.sol  # Comprehensive test suite
└── script/
    └── BatchCallAndSponsor.s.sol  # Deployment scripts
```

## Getting Started

### Prerequisites

-   [Foundry](https://book.getfoundry.sh/getting-started/installation) [[memory:3394801]]
-   [pnpm](https://pnpm.io/installation) (for managing Node.js dependencies)

### Installation

1. Clone the repository

```bash
git clone <repository-url>
cd eip-7702-project
```

2. Install dependencies

```bash
pnpm install
forge install
```

### Building

```bash
forge build
```

### Testing

```bash
forge test
```

For verbose output with console logs:

```bash
forge test -vv
```

## Test Scenarios

The project includes comprehensive tests demonstrating various use cases:

1. **Direct Execution**: Account executing batch transactions directly
2. **Sponsored Execution**: Third-party sponsoring transaction execution
3. **Security Tests**:
    - Wrong signature verification
    - Replay attack prevention

## Usage Examples

### 1. Direct Batch Execution

```solidity
// Execute multiple transactions in a batch
BatchCallAndSponsor.Call[] memory calls = new BatchCallAndSponsor.Call[](2);

// ETH transfer
calls[0] = BatchCallAndSponsor.Call({
    to: recipient,
    value: 1 ether,
    data: ""
});

// Token transfer
calls[1] = BatchCallAndSponsor.Call({
    to: tokenAddress,
    value: 0,
    data: abi.encodeCall(IERC20.transfer, (recipient, amount))
});

// Execute the batch
batchCallAndSponsor.execute(calls);
```

### 2. Sponsored Execution

```solidity
// Prepare the batch calls
BatchCallAndSponsor.Call[] memory calls = //... prepare calls

// Sign the batch with account's private key
bytes32 digest = keccak256(abi.encodePacked(nonce, encodedCalls));
bytes memory signature = // ... sign the digest

// Any address can execute with valid signature
batchCallAndSponsor.execute(calls, signature);
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

-   [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702) - For the specification of account abstraction through delegation
-   [OpenZeppelin](https://openzeppelin.com/) - For secure contract dependencies
-   [Foundry](https://book.getfoundry.sh/) - For the development framework
