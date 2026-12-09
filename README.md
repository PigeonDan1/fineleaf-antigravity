# Fineleaf Antigravity Plugin

> **Upstream Integration**: This integration is being contributed directly to upstream Fineleaf under `integrations/antigravity/` + `docs/integrations/antigravity.md` in [whk-sjtu/fineleaf#28](https://github.com/whk-sjtu/fineleaf/pull/28).

Native **Antigravity Sidecar UI** integration for [Fineleaf](https://github.com/whk-sjtu/fineleaf) — embed Fineleaf's 4-pane synchronized LaTeX and PDF review workspace directly inside Antigravity's right-hand auxiliary pane, with zero port forwarding and a shared local CLI sync bridge.

## Why This Plugin Exists

Running Fineleaf directly inside Antigravity's Sidecar Aux Pane hits three host-specific constraints that this plugin solves cleanly without modifying upstream Fineleaf files:

1. **`plugin://` Custom Origin & ES Module CORS**: Antigravity loads sidecar webviews under Electron's `plugin://` scheme, which rejects CORS-mode ES module fetches (`<script type="module">` and dynamic `import()`). `build-bundle.mjs` bundles Fineleaf's unmodified `public/app.js` and `public/pdfjs/pdf.min.mjs` into a classic IIFE (`dist/app.bundle.js`) with `import.meta.url` mapped to `window.location.href`.
2. **PDF.js Worker Compatibility**: Instead of spawning `new Worker('plugin://.../pdf.worker.min.mjs', { type: 'module' })`, `build-bundle.mjs` packages `pdf.worker.min.mjs` as a classic IIFE (`dist/pdf-worker.bundle.js`) exposing `globalThis.pdfjsWorker`, which PDF.js natively consumes in-thread.
3. **Sidecar Token & Single-DB Dual Bridge**: `server.mjs` enforces `ANTIGRAVITY_SIDECAR_UI_TOKEN` on the Antigravity gateway port (`127.0.0.1:${ANTIGRAVITY_SIDECAR_WEB_PORT}`), injects a CSP-safe external `sidecar-bridge.js` (attaching `X-Sidecar-Token` and preserving `Authorization`), and simultaneously exposes a local CLI bridge port (default `3456`, configurable via `FINELEAF_CLI_PORT` or `.env` `PORT`) backed by the **exact same SQLite connection** so `fineleaf.py pull` / `push-paper` / `push-pdf` stay in lockstep with the UI.

## Directory Layout

```text
fineleaf-antigravity/
├── plugin.json                        # Antigravity plugin manifest
├── assets/logo.svg                    # Plugin icon (MIT, from Fineleaf)
├── scripts/setup.sh                   # One-command bundler & local config helper
├── skills/fineleaf-review/SKILL.md    # Agent workflow skill for human-agent review
└── sidecars/fineleaf/
    ├── sidecar.json                   # Aux Pane sidecar descriptor
    ├── launch.sh                      # Portable Node >= 24 + config launcher
    ├── build-bundle.mjs               # Classic IIFE bundler (esbuild)
    ├── server.mjs                     # Dual-listener sidecar + CLI host
    └── package.json
```

## Quick Start

### 1. Prepare Fineleaf for Your Manuscript

```bash
git clone https://github.com/whk-sjtu/fineleaf.git /path/to/fineleaf
cd /path/to/fineleaf
python3 src/cli/fineleaf.py init --tex /path/to/main.tex --pdf /path/to/main.pdf
python3 src/cli/fineleaf.py build --pdf /path/to/main.pdf
```

> Ensure `AUTH_MODE=none` (for solo loopback use) or `passcode`/`accounts` is set in `/path/to/fineleaf/.env`.

### 2. Install & Configure the Plugin

Clone this repository into `~/.gemini/config/plugins/fineleaf`, then run:

```bash
git clone https://github.com/PigeonDan1/fineleaf-antigravity.git ~/.gemini/config/plugins/fineleaf
cd ~/.gemini/config/plugins/fineleaf
./scripts/setup.sh --fineleaf-dir /path/to/fineleaf
```

Optional flags:
- `--node-bin /path/to/node` — pin a specific Node.js `>= 24` binary (otherwise auto-detected from `<fineleaf>/.runtime/node/bin/node`, `PATH`, nvm, fnm, or Volta).
- `--cli-port 3456` — override the local CLI sync bridge port (set `0` to disable the extra CLI listener).
- `--config-scope xdg` — write config to `~/.config/fineleaf-antigravity/config.json` instead of `sidecars/fineleaf/config.local.json`.

### 3. Enable in Antigravity & Push PDF

Enable the **Fineleaf Paper Review** plugin in Antigravity's Customizations view, open the **Fineleaf Paper Review** tab in the right-hand side pane, and push your compiled PDF once:

```bash
cd /path/to/fineleaf
NO_PROXY=127.0.0.1,localhost python3 src/cli/fineleaf.py push-paper
NO_PROXY=127.0.0.1,localhost python3 src/cli/fineleaf.py push-pdf /path/to/main.pdf
```

## Configuration Precedence

Zero paths are hardcoded. At runtime, `launch.sh` and `server.mjs` resolve settings in order:

1. Environment variables: `FINELEAF_DIR`, `FINELEAF_NODE_BIN`, `FINELEAF_CLI_PORT`, `FINELEAF_PRELOAD_PATH`, `FINELEAF_SIDECAR_DEBUG=1`
2. `sidecars/fineleaf/config.local.json` (gitignored)
3. `${ANTIGRAVITY_EXECUTABLE_DATA_DIR}/config.json`
4. `${XDG_CONFIG_HOME:-~/.config}/fineleaf-antigravity/config.json`

If launched before `FINELEAF_DIR` is configured, the sidecar serves a friendly setup guide page instead of crash-looping.

## License

MIT License — see [LICENSE](./LICENSE). Upstream [Fineleaf](https://github.com/whk-sjtu/fineleaf) is MIT-licensed by the Fineleaf Contributors.
