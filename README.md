# govno
<img src="assets/hash-layer.png" alt="Hash Layer Banner" />

# в›Џ Hash Layer Miner

This is a Node.js CPU miner for Hash Layer вЂ” a permissionless Proof-of-Work layer built on top of Sui. It allows anyone to contribute raw computation to a decentralized chain of blocks, each linked by hash and validated through transparent difficulty rules. The miner connects to the Sui network, reads the current chain state, constructs candidate blocks, and searches for a valid nonce that satisfies the current difficulty target. Once a valid block is found, it submits the result to the network.

<img src="assets/РЎРЅРёРјРѕРє СЌРєСЂР°РЅР° 2025-10-18 170003.png" alt="Hash Layer Banner" />

---




## рџ“¦ Requirements

- [<img src="https://nodejs.org/static/images/favicons/favicon.png" alt="Node.js Logo" width="14"/> Node.js](https://nodejs.org/)
- [<img src="https://cdn.prod.website-files.com/6425f546844727ce5fb9e5ab/643773c0d96a22a83c5baf48_Sui_Favicon.png" alt="sui Logo" width="14"> A Sui wallet](https://sui.io/get-started) (mnemonic 12 words) and 1 SUI
- <img src="https://cdn-icons-png.flaticon.com/512/8186/8186331.png" alt="CPU" width="14"/> 1 CPU core, 512mb RAM

---

## рџљЂ Getting Started

### 1. Install node.js
 [<img src="https://nodejs.org/static/images/favicons/favicon.png" alt="Node.js Logo" width="14"/> Node.js official website](https://nodejs.org/en/download)

### 2. Download the miner

If you're using Git:

```bash
git clone https://github.com/GemsGame/hash-layer-miner.git
cd hash-layer-miner

# ensure helper scripts are executable (first run only)
chmod +x deploy/*.sh

```
Or just download the ZIP and unzip it.

### 3. Install dependencies
```bash
npm install
```
### 4. Configure your environment

Create a `.env` file with your configuration:
```bash
# Network configuration
NETWORK=mainnet
# NETWORK=testnet

# Sui wallet mnemonic (12 words)
MNEMONIC="word word word word word word word word word word word word"

# Contract addresses (get from Hash Layer documentation)
HASH_CONTRACT=0x...
CHAIN_OBJECT=0x...
BALANCE_KEEPER=0x...
MINING_CONTROLLER=0x...

# GPU mining configuration (optional)
GPU_ENABLED=false
GPU_BATCH_SIZE=50000000  # 50M recommended for better GPU utilization
```

Alternatively, you can use `.env.secrets` for sensitive data:
```bash
MNEMONIC="word word word word word word word word word word word word"
```

### 5. Start mining

**Option 1: Using npm (requires Node.js)**
```bash
npm run start
```

**Option 2: Using batch file (Windows)**
```bash
start-miner.bat
```

**Option 3: Build executable**
```bash
npm install
npm run build:exe
# Then run: hash-layer-miner.exe
```

**Option 4: Smart GPU Mining (auto-optimization)**
```bash
# Automatically finds optimal batch size for maximum GPU utilization
.\auto-gpu.bat
# or
.\smart-gpu-miner.ps1
```

**Option 5: GPU Benchmark (manual testing)**
```bash
.\gpu-benchmark.ps1
# This will test different batch sizes and recommend the best one
```
### 6. Mint coins
After mining you can mint your reward by that command.
```bash
npm run mint
```
---

## 📦 Deployment from Tarball (Ubuntu servers)

Deploy only the required files to a mining host and keep everything reproducible.

### 1. Build the archive on the primary machine
```bash
./deploy/package.sh            # creates release/hash-layer-miner-package.tar.gz
```

### 2. On the target Ubuntu server (22.04 / 24.04)
```bash
tar xf hash-layer-miner-package.tar.gz
cd hash-layer-miner
sudo ./deploy/install.sh
```

`install.sh` will:
- install system dependencies (build-essential, CUDA Toolkit ≥ 12.4, NVIDIA driver) and Node.js 20
- detect all NVIDIA GPUs, derive the correct SM architectures, and compile the CUDA miner accordingly
- build the TypeScript control plane
- prompt for your mnemonic and desired batch size (defaults to ~1e9 nonces per GPU) and write `config.json`

If the NVIDIA driver was freshly installed, the script may ask you to reboot and rerun it to finish GPU detection.

### 3. Start mining
```bash
./deploy/run.sh
```

After finding a block, mint rewards with:
```bash
npm run mint
```
## рџ”— Useful Links
- рџ’¬ [Hash Layer Telegram](https://t.me/hash_layer)
- рџЊђ [Hash Layer Twitter](https://x.com/hashLayer2)
- рџ§  [Hash Layer Whitepaper](https://bafkreihstayvzbnbzoewopnmwsvqck2w3h2adrcuoc46pob4visefsy6k4.ipfs.w3s.link)
- рџ“¦ [Hash Layer Miner Repository](https://github.com/GemsGame/hash-layer-miner)


## рџЊђ Hash Layer Network Features

- **Permissionless Mining**  
  Anyone can participate in mining without registration, permissions, or centralized coordination.

- **On-Chain Events Instead of Objects**  
  Each block is emitted as an event, reducing gas costs and simplifying verification.

- **Linear Emission Model**  
  Smooth reward decay over time without abrupt halvings, enabling predictable token distribution.

- **Dynamic Difficulty Adjustment**  
  Difficulty recalibrates every 1440 blocks to maintain a stable mining tempo.

- **Transparent Verification**  
  The full block history is accessible via RPC, from genesis to the latest block.

- **Programmable Data Layer**  
  Each block includes a `data` field for storing messages, NFT triggers, or other on-chain payloads.

- **Minimal Overhead**  
  The architecture avoids shared objects and persistent storage, enabling scalable mining with low cost.

- **Cryptographic Integrity**  
  Every block includes a `previous_hash`, forming a verifiable chain of computational work.

- **Sui Integration**  
  Built on SuiвЂ™s object-oriented architecture for high throughput and secure execution.

----
