# 🕹️ ROM Vault Official Wiki

Welcome to the technical documentation and operational wiki for **ROM Vault** — a retro gaming preservation portal, 1G1R archive manager, and in-browser WebAssembly emulation suite built with **Next.js 16 (App Router)**, **React 19**, **TypeScript**, and **MariaDB**.

---

## 📖 Table of Contents

| Page | Coverage |
| :--- | :--- |
| **[🚀 Setup & Installation](Setup-and-Installation)** | MariaDB migrations, `.env.local` configuration, systemd service (`39254`), and Nginx COOP/COEP reverse proxy. |
| **[🏛️ Architecture & Pipelines](Architecture-and-Pipelines)** | Next.js 16 `proxy.ts`, startup cache pre-warming (`instrumentation.ts`), HTTP 206 byte-range streaming, and scanner mutex. |
| **[🎮 2P Rooms & Netplay](2P-Rooms-and-Netplay)** | WebRTC couch play (including **TabStationToo PS2**), Desktop (18) vs. Mobile (12) emulator lists, and GB/GBC/GBA Link Cable. |
| **[💾 Cloud Memory Cards](Cloud-Memory-Cards)** | Multi-slot PS1 (`.mcr`), PS2 (`.ps2`), and universal `.srm` / `.state` synchronization with `sendBeacon` unload flushing. |
| **[🎨 Community Contribution Center](Community-Contribution-Center)** | Multi-asset batch staging, 150 MB direct video uploads (`ffmpeg`), magic-byte checks, and YouTube COEP exemption. |
| **[🗂️ 1G1R Curation & Metadata](1G1R-Curation-and-Metadata)** | 1G1R parent/clone isolation, MAME vs. Neo Geo (`fbneo`) & BIOS separation, `gamelist.xml`, and IGDB sequel matching. |
| **[🛡️ Security & Hardening](Security-and-Hardening)** | HMAC-SHA256 + MariaDB session revocation, rate limiting, path traversal guards, and Xbox USB haptic safeguards. |

---

## 🏗️ High-Level System Architecture

```mermaid
flowchart TD
    Browser["Browser (Desktop / Mobile)"] -->|"HTTPS /roms"| Nginx["Nginx Reverse Proxy<br/>(COOP/COEP on Emulator Routes)"]
    Nginx -->|"HTTP :39254"| Proxy["Next.js 16 src/proxy.ts<br/>(HMAC + MariaDB Auth Gate)"]
    Proxy --> App["App Router SSR & APIs"]
    App -->|"Startup Pre-Warm"| Scanner["ROM Scanner & 1G1R Catalog<br/>(STORAGE_ROOT)"]
    App -->|"Connection Pool"| DB[("MariaDB<br/>rom_vault")]
    Browser -->|"WASM + WebGL + WebAudio"| Emu["EmulatorJS / TabStationToo / Gecko"]
    Browser <-->|"WebRTC Video + P2 Inputs / Link Cable"| Peer["2P Room Partner"]
```

---

## 🎮 Supported Platforms (18 Systems)

| Platform Family | Systems | Emulation Engine |
| :--- | :--- | :--- |
| **Nintendo** | `NES`, `SNES`, `N64`, `GB`, `GBC`, `SGB`, `GBA`, `GameCube` | EmulatorJS + **Gecko** (GameCube) + **Gambatte-GameVault** |
| **Sony** | `PS1`, `PS2` | EmulatorJS (`pcsx_rearmed`) + **TabStationToo** (PCSX2 WASM) |
| **Sega** | `Master System`, `Game Gear`, `Genesis / Mega Drive`, `Sega 32X`, `Saturn`, `Dreamcast` | EmulatorJS (`smsplus`, `genesis_plus_gx`, `picodrive`, `yabause`, `flycast`) |
| **Arcade** | `MAME`, `SNK Neo Geo` | EmulatorJS (`mame2003_plus`, `fbneo`) |
