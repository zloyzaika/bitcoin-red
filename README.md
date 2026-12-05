<div align="center">
  <img src="graphics/bitcoin-red-circle.svg" width="130" alt="Bitcoin Red Logo" />
  <h1>Bitcoin Red (BTCR)</h1>
  <p><strong>Post-Quantum CPU-Mineable Hybrid Peer-to-Peer Electronic Cash</strong></p>
  
  <p>
    <img src="https://shields.io" alt="License: MIT" />
    <img src="https://shields.io" alt="PoW: Yespower 1.0" />
    <img src="https://shields.io" alt="Block Size: 32 MB" />
    <img src="https://shields.io" alt="DAA: ASERT" />
    <img src="https://shields.io" alt="Security: Post-Quantum liboqs" />
    <img src="https://shields.io" alt="Supply: 21M BTCR" />
  </p>
</div>

---

## What is Bitcoin Red?

**Bitcoin Red (BTCR)** is a next-generation, hybrid peer-to-peer electronic cash system designed to withstand the advent of quantum computing while preserving the foundational ethos of decentralized, fair-launch cryptocurrency.

By merging the battle-tested reliability of **Bitcoin Core (v32.1)** with the proven scalability of **Bitcoin Cash**, BTCR offers a robust architecture tailored for the post-quantum era:
- **Post-Quantum Ready**: Cryptographic agility via `liboqs` (NIST-standardized `ML-DSA` and `Falcon`). Because post-quantum signatures are inherently larger than classical ECDSA/Schnorr signatures, the **32 MB block size** ensures the network remains uncongested and transactions stay cheap, even under heavy cryptographic load.
- **Egalitarian Mining**: The `Yespower 1.0` Proof-of-Work algorithm is strictly optimized for general-purpose CPUs, providing fierce resistance against ASIC and GPU monopolization. This guarantees a 100% fair launch and ongoing network decentralization.
- **Stable Difficulty**: The per-block **ASERT** (Absolutely Scheduled Exponentially Rising Targets) difficulty adjustment algorithm with a 2-day half-life ensures smooth, predictable block times (`10 minutes`), shielding the network from the volatile hashrate swings typical of CPU-bound mining ecosystems.

---

## Technical Specifications

| Parameter | Specification |
| :--- | :--- |
| **Consensus / Base** | Hybrid Bitcoin Core (v32.1) + Bitcoin Cash DAA |
| **Proof-of-Work Algorithm** | `Yespower 1.0` (`N = 2048`, `r = 32`, personalization: `"Bitcoin Red BTCR"`) — CPU-only, ASIC & GPU resistant |
| **Post-Quantum Cryptography** | Open Quantum Safe (`liboqs` / NIST standards: `ML-DSA`, `Falcon`) |
| **Difficulty Adjustment** | Per-block `ASERT` (2-day half-life) |
| **Max Block Size / Weight** | `32 MB` (`128,000,000` weight units) |
| **Block Target Time** | `10 minutes` (`600 seconds`) |
| **Max Supply** | `21,000,000 BTCR` |
| **Initial Block Reward** | `50 BTCR` (halving every `210,000` blocks) |
| **Premine** | `0%` (100% Fair Launch) |
| **Network Ports** | P2P `9333` \| RPC `9332` |
| **Address Prefixes** | `btcr1q...` (Bech32 / SegWit) \| `R...` (Legacy Base58) |
| **Default Data Directory** | `~/.bitcoinred` |
| **Binaries** | `bitcoinredd`, `bitcoinred-cli` |

---

## Building from Source (Ubuntu / Debian)

### 1. Install Dependencies
Ensure your system is up to date and install the required build tools and libraries:
```bash
sudo apt update
sudo apt install -y build-essential cmake libevent-dev libboost-dev libsqlite3-dev ninja-build libssl-dev pkg-config git
```

### 2. Install Post-Quantum Library (`liboqs`)
Build and install Open Quantum Safe (`liboqs`) before compiling the node:
```bash
git clone --depth 1 https://github.com
cd liboqs
cmake -GNinja -B build -DBUILD_SHARED_LIBS=ON -DOQS_USE_OPENSSL=ON
ninja -C build
sudo ninja -C build install
sudo ldconfig
cd ..
```

### 3. Compile Bitcoin Red (`BTCR`)
Configure and build the daemon and CLI client using all available CPU threads:
```bash
cmake -B build -DBUILD_TESTS=OFF -DENABLE_IPC=OFF
cmake --build build -j\$(nproc)
```

---

## Running a Node & Solo CPU Mining

### 1. Start the Daemon
Launch the **Bitcoin Red** background node (data will be stored in `~/.bitcoinred`):
```bash
./build/bin/bitcoinredd -daemon
```

### 2. Create a Wallet & Generate an Address
Create your primary wallet and generate a native `btcr1q...` address:
```bash
./build/bin/bitcoinred-cli createwallet "main"
./build/bin/bitcoinred-cli getnewaddress
```

### 3. Solo CPU Mining
Mine blocks directly to your `btcr1q...` address using `Yespower 1.0`:
```bash
./build/bin/bitcoinred-cli generatetoaddress 1 "YOUR_BTCR_ADDRESS"
./build/bin/bitcoinred-cli getbalance
```

---

## Roadmap

- **Phase 1 — Core Hybrid & Yespower Mainnet Launch:** Release of Bitcoin Red v1.0.0 with 32 MB blocks, per-block ASERT difficulty adjustment, and fair CPU-only `Yespower 1.0` Proof-of-Work.
- **Phase 2 — Post-Quantum Signature Activation & Ecosystem:** Soft-fork activation of native `ML-DSA` / `Falcon` quantum-resistant address types via `liboqs`, public Block Explorer, and seed infrastructure.
- **Phase 3 — Mining Pools & Exchange Listings:** Open-source Stratum pool software for `Yespower 1.0`, third-party wallet integrations, and community-driven exchange listings.

---

## License

Bitcoin Red (`BTCR`) is released under the terms of the **MIT License**. See [COPYING](COPYING) for more information or visit [https://opensource.org](https://opensource.org).
