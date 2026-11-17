# 🎨 Community Asset Contribution Center (`/contribute`)

The Contribution Center (`/roms/contribute`, `src/components/contribute/ContributeClient.tsx`, `/api/contribute/upload`) lets community members fill missing artwork, gameplay videos, and game overviews, earning leaderboard points upon Admin approval.

---

## 1. Multi-Asset Batch Staging

* Each game modal maintains per-category drafts (`queuedAssets`) across all 8 categories:
  `2D Box Front`, `3D Box`, `Screenshot`, `Title Screen`, `Clear Logo`, `Disc / Cartridge`, `Gameplay Video`, and `Story / Overview`.
* Switching tabs preserves staged files, URLs, and story drafts, displaying a **`Staged`** badge on populated tabs and a **`Staged for Submission (N)`** summary bar before batch upload.

---

## 2. Gameplay Video & Image Intake Rules

* **Images:** Accepts direct uploads and external URLs across PNG, JPG/JPEG/JFIF, WEBP, GIF, AVIF, BMP, TIFF, ICO, and SVG with server-side magic-byte verification.
* **Gameplay Videos:** Accepts **either**:
  * **YouTube URLs** (`youtube.com/watch?v=...` or `youtu.be/...`), previewed via `https://www.youtube.com/embed/...` (`referrerPolicy="strict-origin-when-cross-origin"`).
  * **Direct Video Uploads** up to **150 MB** (`.mp4`, `.webm`, `.mov`, `.m4v`, `.mkv`, `.avi`); non-MP4 containers are automatically transcoded to H.264/AAC `.mp4` via `ffmpeg`.

---

## 3. Proxy Body Limit & Nginx `COEP` Exemption

* **Next.js 16 `proxyClientMaxBodySize`:** `next.config.ts` configures `experimental.proxyClientMaxBodySize: "160mb"` so `src/proxy.ts` does not truncate large video uploads at the default 10 MB limit.
* **Nginx `COEP` Exemption:** `/roms/contribute` and `/roms/admin` use dedicated `location ^~` blocks **without** `Cross-Origin-Embedder-Policy: credentialless` so YouTube preview iframes connect cleanly without `refused to connect` errors.
