# AutoClip Desktop on Omarchy (Linux x86_64)

Workflow for building and running the AutoClip desktop app on an Omarchy Linux
machine, as exercised on the local `desktop` branch (2026-12-02). This is a
**dev workflow** (`cargo tauri dev`): the repo has no official Linux packaging
path — the PBS Python pins and static ffmpeg pins in `scripts/lib/` only cover
macOS and Windows triples, and only `build_macos_arm.sh` / `build_windows_x64.sh`
exist. Do not expect a Linux installer from this tree.

## 1. System dependencies

Tauri v2 on Linux needs these system libraries (all present on the reference
Omarchy machine; check with `pkg-config`):

```bash
pkg-config --exists webkit2gtk-4.1 && echo OK   # WebView
pkg-config --exists gtk+-3.0       && echo OK   # windows
pkg-config --exists glib-2.0       && echo OK
pkg-config --exists ayatana-appindicator3-0.1 && echo OK   # tray icon
```

WebKit's media pipeline also needs the GStreamer plugin set; without it any
`<video>` load aborts the `WebKitWebProcess` (see §8). Arch package names are
`gst-*`, not Debian's `gstreamer-plugins-*`:

```bash
gst-inspect-1.0 autoaudiosink >/dev/null && echo OK   # audio sink (gst-plugins-good)
gst-inspect-1.0 qtdemux      >/dev/null && echo OK    # MP4/MOV demuxer
sudo pacman -S --needed gst-plugins-good gst-plugins-bad gst-plugins-ugly gst-libav
```

## 2. Toolchain via mise

Everything is user-level via mise (never sudo). The project pins the same
versions as CI (`scripts/lib/desktop_toolchain.env`) in a committed
`mise.toml` + `mise.lock`:

```toml
min_version = "2026.11.0"

[env]
LLM_PROVIDER = "deepseek"   # see step 5

[tools]
ffmpeg = "9.1.0"
node = "20.20.2"
python = "3.13.13"
rust = "1.100.0"
tauri-cli = "2.12.5"
```

```bash
mise install          # installs all declared tools (≈90s fresh)
mise ls --current     # verify resolution from this directory
```

Linux-specific notes:

- `scripts/install_tauri_cli.sh` does **not** work on Linux — it only has
  macOS arm64 / Windows x64 assets and checksums. The mise `tauri-cli` backend
  is the Linux path and provides the **`cargo-tauri`** binary (there is no
  `tauri` binary; invoke it as `cargo-tauri --version` or let cargo resolve
  the `tauri` subcommand).
- Run project commands through mise so the pinned tools are on PATH:
  `mise x -- <cmd>` from the repo root (or `frontend/`).

## 3. Frontend dependencies

```bash
cd frontend && mise x -- npm ci
mise x -- npm run typecheck   # quick sanity check
```

## 4. Backend virtualenv

The Rust host (`src-tauri/src/backend_manager.rs`) resolves the Python backend
in dev mode as **`<repo-root>/venv/bin/python` — no leading dot**. A `.venv`
will be silently ignored. Create it from the pinned Python:

```bash
mise x -- python -m venv venv
venv/bin/pip install -r requirements.txt
```

(`venv/` and `.venv/` are both gitignored.)

## 5. LLM provider (DeepSeek)

`mise.toml` carries `[env] LLM_PROVIDER = "deepseek"` so it flows through
`mise x -- cargo tauri dev` into the backend process. The API key is **not**
stored in the repo or any config file: the backend
(`backend/core/llm_manager.py`) reads it from the shell environment via its
fallback chain `API_DEEPSEEK_API_KEY` → `DEEPSEEK_API_KEY`. Make sure
`$DEEPSEEK_API_KEY` is set in your environment; never copy the key into
tracked files, `.env`, or docs.

Without `settings.json` in `~/.local/share/AutoClip`, the env-var provider
wins. If you later save a provider through the app's Settings page, that saved
choice takes precedence over the environment variable.

## 6. Launch

```bash
cd src-tauri && mise x -- cargo tauri dev
```

On first run cargo compiles the whole workspace (673 units, ≈4 minutes);
subsequent runs are fast. In the background, redirect to a log:

```bash
cd src-tauri && mise x -- cargo tauri dev > /tmp/autoclip-tauri-dev.log 2>&1 &
```

What starts automatically:

- vite dev server on `http://localhost:3000` (`beforeDevCommand`)
- the Tauri window (`target/debug/autoclip-desktop`)
- the Python backend from `venv/bin/python`, in desktop mode: **local queue +
  SQLite, no Redis required**. Its port is written to
  `~/.local/share/AutoClip/backend.port` each run.

Data directory: `~/.local/share/AutoClip/` (`autoclip.db`, `logs/`,
`whisper-runtime/` — faster-whisper auto-installs on first startup).

## 7. Verify

```bash
tail /tmp/autoclip-tauri-dev.log
# expect: "已初始化openai提供商，模型: deepseek-flash, base_url_host: api.deepseek.com"

PORT=$(cat ~/.local/share/AutoClip/backend.port)
curl -s "http://127.0.0.1:$PORT/api/v1/settings/" | python3 -m json.tool | head -30
# api_provider: deepseek, api_model: deepseek-flash
```

The settings API shows an empty key field for the env-sourced key — expected.
A "未找到 API 密钥配置" / provider-key warning means the env vars did not
reach the backend process (check you launched through `mise x` with
`$DEEPSEEK_API_KEY` set).

## 8. Known dev-mode quirks

- **Example cover 404**: `frontend/vite.config.ts` sets no `server.fs.allow`,
  so Vite's inferred workspace root (`frontend/`, the nearest `package.json`)
  is the only allowed root and `backend/assets/example/cover.jpg` is refused —
  the example cover doesn't render in dev mode. Cosmetic.
- **Harmless warnings**: `@tauri-apps/api/dialog` in `optimizeDeps.include`
  (resolves on first page load), stale browserslist data, `chrono` unused
  dependency, dead-code warning in `src/power.rs`.
- **Video load kills the webview (SIGABRT)**: with only `gstreamer` +
  `gst-plugins-base` installed, loading any `<video>` — the import page's
  duration probe (`CreativeImport.tsx` builds a `<video preload="metadata">`
  from the picked file), project thumbnails, the results player — logs
  `GStreamer element autoaudiosink not found`, then `g_signal_connect_data:
  assertion 'G_TYPE_CHECK_INSTANCE (instance)' failed`, and aborts the
  `WebKitWebProcess`. The window goes blank with a "Process crashed:
  WebKitWebProcess" toast; the host process keeps running. This is a missing
  system dependency, not an app bug: install the plugin set from §1 and
  relaunch. Dumps: `coredumpctl list --since -1h`, then
  `coredumpctl info <pid>`; the crash site is `libwebkit2gtk-4.1` right after
  `abort()`. Note the pre-install signature is easy to misread as a file-picker
  crash: it fires *after* the file is selected, once the probe video element
  loads.
- **Port 3000 in use**: vite fails to start; kill the stale process
  (`kill` the vite pid from `ss -tlnp | grep :3000`).
- **Restart flow**: stop the `cargo tauri dev` process (it cascades to the
  app, vite, and backend), then relaunch. Confirm with `ss -tlnp` that 3000
  and the old backend port are free first.

## 9. Branch context

The `desktop` branch tracks `upstream/main` with a **merge-safe layout**: it
does not edit files upstream owns, so `git merge upstream/main` is
conflict-free.

- `src-tauri/tauri.conf.json` is **upstream's copy, unmodified**. The old
  Linux-only prune (no `bundle.macOS` / `bundle.windows` /
  `plugins.updater.windows` / `.icns` / `.ico`, commit `f08c5b00`) was
  reverted: those icons are tracked and those bundle blocks are inert on
  Linux (verified: `cargo tauri dev` boots fine with the upstream config).
  Upstream's version bumps and CSP now arrive with the merge.
- `frontend/src/i18n/locales/*.json` are upstream-owned. Indonesian
  localizations for keys upstream ships in English live in the
  **desktop-only** `frontend/src/i18n/overrides/id.json`, merged into the
  effective catalog at load time (`ensureLocaleLoaded`) and in
  `frontend/tests/i18n.test.cjs`. When a merge adds new keys, translate
  them there; tests flag stale overrides (key renamed upstream) or CJK
  leaking into values.
- The Windows-gated Rust source (`#[cfg(windows)]`, `windows-sys`) stays in
  the tree — it is inert on Linux.
- `src-tauri/gen/schemas/capabilities.json` may drift from upstream: it is a
  generated schema and desktop regenerates it for the pinned toolchain
  (`dialog:default`). Not a merge conflict source.
