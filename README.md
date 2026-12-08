# SealNet Core (SLNT) — Layer-1 Native Asset & Commerce Blockchain

SealNet is an independent Layer-1 UTXO blockchain with KAWPOW Proof-of-Work consensus and protocol-level native asset issuance. Designed for self-custody digital commerce, merchant loyalty rewards (`SEALGOLD`), and low-latency value transfer—no smart-contract attack surfaces, no wrapped-token bridges.

Website: [sealnetchain.tech](https://sealnetchain.tech) · Explorer: [explorer.sealnetchain.tech](https://explorer.sealnetchain.tech) · Pool: `stratum+tcp://pool.sealnetchain.tech:3333`

---

## The Mission

Practical Layer-1 infrastructure built for real merchant utility and independent miners.

* **GPU-Accessible Security.** KAWPOW Proof-of-Work keeps mining accessible to commodity GPUs and independent pool operators rather than centralized ASIC farms.
* **Protocol-Level Native Assets.** Assets like `SEALGOLD` are enforced directly by consensus rules at the UTXO layer—eliminating third-party smart-contract exploits and high gas fees.
* **Real Commerce Utility.** Built to power self-custody loyalty rewards, discount vouchers, and peer-to-peer payments across EdTech, TravelTech, and e-commerce platforms.

---

## Key Parameters

| Parameter | Value |
| :--- | :--- |
| **Ticker** | `SLNT` |
| **Primary Protocol Asset** | `SEALGOLD` (Fixed Supply: `21,000,000`, `reissuable = 0`) |
| **Consensus** | Proof-of-Work: KAWPOW (ASIC-resistant) |
| **Max Supply (`SLNT`)** | `21,000,000 SLNT` — `5.00 SLNT` initial block reward |
| **Mainnet Ports** | P2P `18844`, RPC `18845` |
| **Client User-Agent** | `/SealNet:4.6.1/` |
| **Config / Data Directory** | `raven.conf` in `~/.sealnet` (Linux) or `%APPDATA%\SealNet` (Windows) — pass `-conf=...` to override |
| **Seed Node** | `130.210.59.11:18844` (compiled-in seed in `src/chainparams.cpp` & `src/chainparamsseeds.h`) |

SealNet is an independent Layer-1 chain—not an ERC-20 or SPL token. It runs on its own genesis block, network magic, P2P/RPC ports, and native UTXO asset layer.

---

## Quickstart

### 1. Get Binaries
Download the pre-compiled release archive for your platform from [GitHub Releases](https://github.com/sealnetchain/sealnet-core/releases) and verify its `SHA256SUMS` hash before running, or build from source using the instructions below.

### 2. Run a Full Node (Linux)
Create your configuration file and start `sealnetd`:

```bash
mkdir -p ~/.sealnet
cat << 'EOF' > ~/.sealnet/raven.conf
server=1
daemon=1
txindex=1
assetindex=1
addressindex=1
rpcuser=sealnetrpc
rpcpassword=CHANGE_THIS_TO_A_STRONG_RANDOM_PASSWORD
rpcallowip=127.0.0.1
addnode=130.210.59.11:18844
EOF

./sealnetd -daemon
./sealnet-cli getblockchaininfo
```

### 3. Mine SLNT
Point any KAWPOW-compatible GPU miner (such as T-Rex, GMiner, Rigel, or WildRig Multi) to the official pool using your `SLNT` wallet address:

```bash
# Example (WildRig Multi / KAWPOW)
wildrig --algo kawpow --url stratum+tcp://pool.sealnetchain.tech:3333 --user YOUR_SLNT_ADDRESS --pass x
```

---

## Building from Source

### Linux / WSL (Ubuntu 22.04 / 24.04 & Debian)
```bash
sudo apt-get update
sudo apt-get install -y build-essential libtool autotools-dev automake pkg-config \
  bsdmainutils python3 libssl-dev libevent-dev libdb++-dev \
  libboost-system-dev libboost-filesystem-dev libboost-chrono-dev \
  libboost-program-options-dev libboost-test-dev libboost-thread-dev

git clone https://github.com/sealnetchain/sealnet-core.git
cd sealnet-core
./autogen.sh
./configure --without-gui --disable-tests --disable-bench --with-incompatible-bdb
make -j$(nproc)
```

---

## Pool Operators & Yiimp Integration

SealNet Core (`v1.0.1`) is plug-and-play compatible with standard Ravencoin v4 / KAWPOW mining pool backends (`yiimp-kawpow`, Mining-Dutch, CoolPool, BowserLab) and connects automatically to the mainnet seed node on first launch.

### Mainnet Chain Parameters

| Parameter | Value |
| :--- | :--- |
| **Algorithm** | `kawpow` |
| **P2P Port** | `18844` |
| **RPC Port** | `18845` |
| **Block Time** | `60s` |
| **Block Reward** | `5 SLNT` (halving every `2,100,000` blocks) |
| **PUBKEY_ADDRESS** | `63` (`0x3f`, addresses start with `S`) |
| **SCRIPT_ADDRESS** | `122` (`0x7a`) |
| **SECRET_KEY** | `128` (`0x80`) |
| **Network Magic (`pchMessageStart`)** | `0x53 0x4c 0x4e 0x54` (`534c4e54` / `SLNT`) |
| **Genesis Hash** | `0000000d374552304787ed8e51f8c706286e59a2b035f6e0460e74ecdaa9bbf0` |
| **Active Seed Node** | `130.210.59.11:18844` |

### Sample `sealnet.conf` for Pool Nodes

Place this in `~/.sealnet/raven.conf` (default config filename read by `sealnetd` / `sealnet-cli`), or save as `~/.sealnet/sealnet.conf` and pass `-conf=~/.sealnet/sealnet.conf`:

```ini
server=1
daemon=1
listen=1
txindex=1
assetindex=1
addressindex=1
rpcport=18845
port=18844
rpcuser=sealnetpool
rpcpassword=CHANGE_THIS_TO_A_STRONG_RANDOM_PASSWORD
rpcallowip=127.0.0.1
rpcbind=127.0.0.1
addnode=130.210.59.11:18844
```

### Build & Verify Pool Node (Ubuntu 22.04 / 24.04)

```bash
./autogen.sh
./configure --without-gui --disable-tests --disable-bench --with-incompatible-bdb
make -j$(nproc)
./src/sealnetd -daemon
./src/sealnet-cli getblocktemplate '{"rules": ["segwit"]}'
```

### Windows Cross-Compilation (Ubuntu / WSL)
```bash
sudo apt-get install -y g++-mingw-w64-x86-64
sudo update-alternatives --set x86_64-w64-mingw32-gcc /usr/bin/x86_64-w64-mingw32-gcc-posix
sudo update-alternatives --set x86_64-w64-mingw32-g++ /usr/bin/x86_64-w64-mingw32-g++-posix

cd depends && make HOST=x86_64-w64-mingw32 -j$(nproc) && cd ..
./autogen.sh
CONFIG_SITE=$PWD/depends/x86_64-w64-mingw32/share/config.site ./configure --prefix=/ --disable-tests --disable-bench --with-libs=no
make -j$(nproc)
```

---

## Roadmap (Near Term)

* **Core Release & Seed Redundancy:** Publish `v1.0.0` binaries and expand public DNS/static seed nodes.
* **Non-Custodial User Light Wallet App:** Mobile and web self-custody wallet supporting `SLNT` and `SEALGOLD` QR payments without running a full node.
* **Merchant API & Loyalty Integrations:** Direct `SEALGOLD` discount redemption and checkout plugins for partner EdTech, TravelTech, and e-commerce platforms.
* **Independent Pool & Exchange Listings:** Onboard community mining pools and spot trading pairs.

---

## Honest Disclosures & Security Notice

* **Early Network Security:** Like any young Proof-of-Work network, chain security scales with the number of independent miners and full nodes. Always wait for sufficient block confirmations on high-value transfers.
* **Custody & Phishing Protection:** Back up your `wallet.dat` and 12-word recovery phrase offline in multiple secure locations. SealNet maintainers and support (`support@sealnetchain.tech`) will **never** ask for your recovery phrase, private keys, or `wallet.dat`.
* **Official Contacts:** General inquiries: `info@sealnetchain.tech` · Support: `support@sealnetchain.tech` · Merchant & Exchange partnerships: `partners@sealnetchain.tech`.

---

## License and Acknowledgments

SealNet Core is open-source software released under the terms of the **MIT License** — see [COPYING](COPYING) or [opensource.org/licenses/MIT](https://opensource.org/licenses/MIT).

SealNet Core is derived from **Raven Core** and **Bitcoin Core** and would not exist without the foundational work of their open-source developers.

---

## Contributing

Contributions are welcome—run an always-on full node, audit the code, or open issues and pull requests at [github.com/sealnetchain/sealnet-core](https://github.com/sealnetchain/sealnet-core).
