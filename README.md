# PS4 Torrent — Homebrew BitTorrent Client for PS4

**Created by [Ângelo Moisés Alves](https://github.com/angeloINTJ)**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GitHub repo](https://img.shields.io/badge/repo-angeloINTJ%2Fps4--torrent-green.svg)](https://github.com/angeloINTJ/ps4-torrent)

**Open source** BitTorrent client for jailbroken PS4, built with the
[OpenOrbis PS4 Toolchain](https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain).
Implements the BitTorrent protocol (BEP 3) from scratch in C++17 — no torrent library,
with its own bencode, metainfo, tracker and peer-wire code. It links the PS4 system
libraries that the OpenOrbis SDK provides (`SceNet`, `SceVideoOut`, `ScePad` and the
others in the `Makefile`) and the toolchain's libc++ and musl libc.

---

## Prerequisites

### On the PS4

| Requirement | Version | Notes |
|---|---|---|
| PS4 with jailbreak | FW ≤ 14.02 | GoldHEN / HEN (FPKG) or Userland ELF Loader (WebKit / BD-J / Lua) |
| USB drive or FTP | — | Place `.torrent` in `/mnt/usb0/` or `/data/pkg/torrents/` |
| Package Installer / ELF Loader | — | GoldHEN Package Installer, Remote PKG Installer, or ELF Loader (port 9021) |

### On the PC (build environment)

| Requirement | Version | How to install |
|---|---|---|
| Ubuntu / Debian | 20.04+ | Or WSL2 on Windows |
| Clang/LLVM | ≥ 12 | `sudo apt install clang-18 lld-18` |
| OpenOrbis Toolchain | ≥ 0.5.2 | [Download](https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain/releases/tag/v0.5.4) |
| OpenSSL 1.1 | 1.1.x | Required by `PkgTool.Core` (packaging) |

---

## Build

### 1. Install Clang and LLD

```bash
sudo apt install -y clang-18 lld-18
```

### 2. Install the OpenOrbis SDK

```bash
# Download and extract the toolchain
wget https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain/releases/download/v0.5.4/toolchain-llvm-18.tar.gz
sudo mkdir -p /opt/openorbis
sudo tar xzf toolchain-llvm-18.tar.gz -C /opt/openorbis/
```

The SDK is extracted to `/opt/openorbis/OpenOrbis/PS4Toolchain/`.
Point the `OO_PS4_TOOLCHAIN` variable to that directory.

### 3. Install OpenSSL 1.1 (for PkgTool.Core)

The `PkgTool.Core` bundled with the toolchain depends on OpenSSL 1.1.
On Ubuntu 24.04+ the `libssl1.1` package was removed — you must compile it:

```bash
wget https://www.openssl.org/source/openssl-1.1.1w.tar.gz
tar xzf openssl-1.1.1w.tar.gz
cd openssl-1.1.1w
./Configure --prefix=$HOME/openssl1.1 --openssldir=$HOME/openssl1.1/ssl shared no-tests linux-x86_64
make -j$(nproc)
mkdir -p $HOME/openssl1.1/lib
cp libssl.so.1.1 libcrypto.so.1.1 $HOME/openssl1.1/lib/
```

### 4. Set up environment variables

Add to your `~/.bashrc`:

```bash
export OO_PS4_TOOLCHAIN=/opt/openorbis/OpenOrbis/PS4Toolchain
export PATH="$HOME/bin:$PATH"
export LD_LIBRARY_PATH="$HOME/openssl1.1/lib:$LD_LIBRARY_PATH"
export DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1
```

Create symlinks for `clang` and `ld.lld`:

```bash
mkdir -p $HOME/bin
ln -sf /usr/bin/clang-18 $HOME/bin/clang
ln -sf /usr/bin/clang++-18 $HOME/bin/clang++
ln -sf /usr/bin/lld-18 $HOME/bin/ld.lld
```

### 5. Clone and build

```bash
git clone https://github.com/angeloINTJ/ps4-torrent
cd ps4-torrent

# Generate assets (param.sfo + icon0.png)
./scripts/setup_assets.sh

# Full build
make
```

The build outputs will be generated at:
```
output/UP0000-BTRC00001_00-0000000000000000.pkg   # FPKG for GoldHEN / HEN (FW <= 14.02)
output/ps4-torrent.elf                            # Standalone ELF for ELF Loaders (BD-J / Lua / WebKit)
output/eboot.bin                                  # Signed Fake SELF binary
```

### 6. Install and Run on the PS4 (FW ≤ 14.02)

1. Place a `.torrent` file in one of the supported locations:
   - **USB Drive:** root `/mnt/usb0/` or `/mnt/usb0/torrents/`
   - **Internal HDD (via FTP):** `/data/pkg/torrents/` (created automatically on first launch)
2. **Option A — GoldHEN / HEN (FPKG):**
   - Install `output/UP0000-BTRC00001_00-0000000000000000.pkg` via GoldHEN Package Installer or Remote PKG Installer
   - Launch **PS4 Torrent** from the dashboard
3. **Option B — ELF Loader (FW 14.00 / 14.02 without FPKG enabler):**
   - Send `output/ps4-torrent.elf` directly to your PS4's ELF loader (e.g. `nc <PS4_IP> 9021 < output/ps4-torrent.elf`)

Downloads are saved to `/data/pkg/downloads/` (or automatically fall back to `/data/downloads/` or `/mnt/usb0/downloads/` if sandbox permissions restrict `/data/pkg`). Progress is displayed directly on the TV screen (1080p framebuffer via `SceVideoOut`) as well as through native PS4 toast notifications.

---

## Architecture

```
ps4-torrent/
├── include/
│   ├── bencode.hpp        — Bencode format parser/encoder (BEP 3)
│   ├── sha1.hpp           — SHA1 header-only (RFC 3174), zero dependencies
│   ├── metainfo.hpp       — .torrent file parser
│   ├── tracker.hpp        — HTTP client for tracker announce
│   ├── peer_wire.hpp      — BitTorrent wire protocol (handshake, messages)
│   ├── piece_manager.hpp  — Piece manager, SHA1 verify, disk writes
│   ├── session.hpp        — Orchestrator: tracker + peer pool + progress
│   └── ui/
│       └── renderer.hpp   — UI layer (debug log + controller input)
│
├── src/
│   ├── bencode.cpp
│   ├── metainfo.cpp
│   ├── tracker.cpp
│   ├── peer_wire.cpp
│   ├── piece_manager.cpp
│   ├── session.cpp
│   ├── shim.cpp            — musl <-> PS4 compatibility (hidden symbols)
│   ├── ui/
│   │   └── renderer.cpp
│   └── main.cpp           — Entry point (eboot)
│
├── assets/
│   ├── param.sfo          — App metadata (generated by the toolchain)
│   └── icon0.png          — 512×512 icon (optional)
│
└── Makefile
```

### Data flow

```
main.cpp
  └─► Session::start()
        ├─► Metainfo::parse()          — reads and parses the .torrent
        ├─► tracker_announce()         — fetches peer list
        ├─► PieceManager (constructor) — allocates files on disk
        ├─► [Thread] tracker_thread()  — periodic re-announce
        ├─► [Thread] progress_thread() — fires ProgressCallback
        └─► run_peer_pool()
              └─► [Thread × N] peer_worker()
                    ├─► PeerConnection::connect()
                    ├─► PeerConnection::handshake()
                    └─► loop:
                          ├─► PeerConnection::read_message()
                          ├─► PieceManager::next_request()
                          ├─► PeerConnection::send_request()
                          └─► PieceManager::receive_block()
                                ├─► SHA1::hash()      — verify piece
                                └─► write_piece()     — write to disk
```

---

## Known limitations (v0.2)

| Limitation | Related BEP | Planned |
|---|---|---|
| HTTP tracker only (no HTTPS or UDP) | BEP 15 | v0.3 |
| No DHT (Distributed Hash Table) | BEP 5 | v0.3 |
| No PEX (Peer Exchange) | BEP 11 | v0.3 |
| No seeding (download only) | BEP 3 | v0.3 |
| Auto-selects the first `.torrent` found | — | v0.3 (Interactive picker) |

---

## Implemented BitTorrent protocol

```
BEP 3  — Base protocol           ✓ Complete
  ├── Bencode                    ✓ decode + encode
  ├── Metainfo (.torrent)        ✓ single-file and multi-file
  ├── Tracker HTTP announce      ✓ compact peers
  ├── Peer wire protocol         ✓ all base protocol messages
  │     ├── Handshake            ✓
  │     ├── Choke/Unchoke        ✓
  │     ├── Interested           ✓
  │     ├── Have/Bitfield        ✓
  │     ├── Request/Piece        ✓
  │     └── Cancel               ✓
  └── SHA1 verification          ✓ per piece
```

---

## Contributing

Pull requests are welcome! The project is open source (MIT) — feel free to
contribute, open issues, or fork. Current priorities:

1. **SDL2 UI** — graphical rendering on the PS4 framebuffer
2. **UDP Tracker** (BEP 15)
3. **DHT** (BEP 5) — trackerless download
4. **Torrent picker** via controller

---

## License

This project is **open source** under the [MIT](LICENSE) license.

Copyright (c) 2026 **Ângelo Moisés Alves**

You are free to use, modify, and distribute this software, provided you keep
the original author credits.

---

## Disclaimer

This software is for educational and research purposes.
The user is responsible for any copyrighted content downloaded with it.
The OpenOrbis Toolchain does not use any proprietary Sony tools or code.
