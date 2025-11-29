# Blockchain Rust

A lightweight, educational blockchain implementation written in Rust. This project demonstrates the core concepts of blockchain technology, including block structure, proof-of-work mining, transaction handling, and chain validation.

## 🚀 Features

- **Block Structure**: Implements standard block headers including index, timestamp, hash, previous block hash, nonce, and difficulty.
- **Proof of Work**: Includes a mining algorithm using SHA256 hashing to solve for a target difficulty.
- **Transaction System**: Supports a UTXO-based (Unspent Transaction Output) transaction model.
- **Chain Validation**: Enforces integrity through hash verification, timestamp checks, and difficulty validation.
- **Dynamic Difficulty**: (Note: The codebase supports difficulty, currently set statically in the example).

## 🛠️ Prerequisites

- **Rust**: Ensure you have Rust and Cargo installed. You can install them from [rustup.rs](https://rustup.rs/).

## 📦 Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/yourusername/blockchain-rust.git
    cd blockchain-rust
    ```

2.  **Build the project:**
    ```bash
    cargo build
    ```

## 🏃 Usage

To run the blockchain simulation:

```bash
cargo run
```

This will:
1.  Mine the **Genesis Block**.
2.  Create a new block with sample transactions.
3.  Mine the new block.
4.  Add the block to the blockchain and validate it.
5.  Print the details of the mined blocks.

### Example Output

```text
Mined genesis block Block[0]: e07d34b8... at: 1764397009393 with: 1 nonce: 244
Mined block Block[1]: a62ccb39... at: 1764397009491 with: 2 nonce: 362
```

## 📂 Project Structure

- `src/lib.rs`: Core type definitions and module exports.
- `src/block.rs`: Definition of the `Block` struct and mining logic.
- `src/blockchain.rs`: The `Blockchain` struct and chain management logic (adding blocks, validation).
- `src/transaction.rs`: Transaction inputs, outputs, and hashing logic.
- `src/hashable.rs`: Trait for objects that can be hashed.
- `src/main.rs`: Entry point running a simulation of the blockchain.


## 📄 License

This project is open source and available under the [MIT License](LICENSE).
