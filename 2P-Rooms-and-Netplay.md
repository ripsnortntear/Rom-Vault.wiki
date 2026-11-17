# 🎮 2P Rooms & WebRTC Netplay

ROM Vault's **2P Rooms** (`src/components/MultiplayerModal.tsx`, `src/types/multiplayer.ts`) provide real-time 2-player multiplayer over WebRTC with automatic room heartbeat polling and 90-second ghost-room pruning.

---

## 1. Platform Support (Desktop vs. Mobile)

All emulator lists are sorted alphabetically by display label:

* **Desktop (All 18 Emulators):**
  `Arcade (MAME)`, `Game Boy (GB)`, `Game Boy Advance (GBA)`, `Game Boy Color (GBC)`, `Nintendo 64 (N64)`, `Nintendo Entertainment System (NES)`, `Nintendo GameCube`, `Sega 32X`, `Sega Dreamcast`, `Sega Game Gear`, `Sega Genesis / Mega Drive`, `Sega Master System`, `Sega Saturn`, `SNK Neo Geo`, `Sony PlayStation (PS1)`, `Sony PlayStation 2 (TabStationToo)`, `Super Game Boy (SGB)`, `Super Nintendo (SNES)`.
* **Mobile (`< 768px` or coarse touch, 12 Systems):**
  `Game Boy (GB)`, `Game Boy Advance (GBA)`, `Game Boy Color (GBC)`, `Nintendo 64 (N64)`, `Nintendo Entertainment System (NES)`, `Sega 32X`, `Sega Genesis / Mega Drive`, `Sega Master System`, `SNK Neo Geo`, `Sony PlayStation (PS1)`, `Super Game Boy (SGB)`, `Super Nintendo (SNES)`.

---

## 2. Couch Play Mode (Shared Screen + Port 2 Injection)

1. **Host Video/Audio Stream:** The host runs the emulator in an iframe and `findCanvasInIframe()` locates the active `<canvas>` (including nested same-origin iframes such as `PS2EmulatorView` → `/roms/tabstationtoo/index.html`) to attach `canvas.captureStream(30)` over WebRTC (with JPEG `frame-sync` fallback).
2. **Guest Input Injection:** Guest keyboard/gamepad inputs are sent over WebRTC DataChannel to the host, which injects them into:
   * **EmulatorJS cores:** `EJS_emulator.gameManager.simulateInput(port, buttonIndex, value)`
   * **TabStationToo (`ps2`):** `VAULT_MP_P1_INPUT` / `VAULT_MP_P2_INPUT` `postMessage` forwarded to the nested iframe, mapped via `LIBRETRO_TO_PS2_PAD` into `api.pad(port, ps2Input, value)`.

---

## 3. Virtual Link Cable Mode (`gb`, `gbc`, `gba`)

* Powered by **Gambatte-GameVault** (`vendor/Gambatte-GameVault`).
* Both players run independent handheld instances with their own ROMs and cloud saves (e.g., *Pokémon Red* ↔ *Pokémon Blue*) and exchange serial link bytes (`link-packet`) over WebRTC DataChannels.
