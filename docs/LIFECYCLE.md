# Development Lifecycle — How This Project Was Built

**Project:** Fintrack / Finance Forge (Rust Loco + SeaORM/libsql backend, Vue/Ionic PWA frontend, Android APK shell, single release binary)
**Method:** Developed end-to-end inside a **GitHub Codespace** (`urban-sniffle-7vggqgjg6vwphwpp4`, under the `ai-user074` account) using **`opencode`** (free-tier models) installed *inside* the Codespace. The host machine never built the project directly — it drove the Codespace over SSH.

---

## 1. The Development Environment

### 1.1 GitHub Codespace (the only build machine)

| Item | Value |
|---|---|
| Codespace | `urban-sniffle-7vggqgjg6vwphwpp4` ("urban sniffle") |
| Account / repo | `ai-user074/finance-game` (pushed also to `Mohit-Panaliya/finance-game`) |
| Auth to Codespace | GitHub fine-grained PAT per account (`~/.ai_user_pat` for `ai-user074`; a second PAT for `Mohit-Panaliya`) |
| Workspace | `/workspaces/finance-game` inside the Codespace |
| Entrypoint | `gh codespace ssh -c urban-sniffle-7vggqgjg6vwphwpp4 -- "<cmd>"` (GitHub CLI on the host) |

The Codespace is a full Linux VM — Rust toolchain (rustup `stable-x86_64`), JDK, Android SDK (`/home/codespace/android-sdk`: build-tools 35, cmdline-tools, platforms/android-35, `ndk.zip` r27c), Gradle 9.7.1 (sdkman, Kotlin 2.4.0 embedded). The NDK ships **zipped** (`ndk.zip`, 664 MB) and must be extracted to `/tmp/opencode/android-ndk-r27c` before Android builds (note: `/tmp` is ephemeral — extraction is lost when the shell session ends, so each Android build session re-extracts it).

### 1.2 sshd inside the Codespace (devcontainer)

The repo carries a devcontainer with **sshd + port forwards** (commit `c364a28 chore: devcontainer with sshd + port forwards`). This gives a real SSH daemon on a known port in addition to `gh codespace ssh`, so you can:

- SSH in with any SSH client (key auth), and
- Port-forward `5155` (server) / `5173` (Vite) to your host/browser.

Practical access used during development:

```bash
# 1) Connect into the Codespace (gh handles the SSH + keys for you)
GH_TOKEN="$(cat ~/.ai_user_pat)" ~/bin/gh codespace ssh -c urban-sniffle-7vggqgjg6vwphwpp4

# 2) Or via the devcontainer sshd (after forwarding):
ssh -p <forwarded-port> codespace@<host>
# forward:  5155 -> server, 8000/5173 -> dev servers
```

The Codespace's built-in GitHub auth means `git push` inside it works with the PAT (`gh auth login --with-token` → `ai-user074`), and a second login can be added for `Mohit-Panaliya` (its PAT, used with `--repo Mohit-Panaliya/finance-game` for releases).

### 1.3 opencode inside the Codespace (free models)

`opencode` is installed **inside** the Codespace, so the AI coding agent ran on the same VM as the code, builds, and tests — no copy-out/copy-in. Command pattern used for every step:

```bash
GH_TOKEN="$(cat ~/.ai_user_pat)" ~/bin/gh codespace ssh -c urban-sniffle-7vggqgjg6vwphwpp4 -- "
  export PATH=/home/codespace/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/bin:\$PATH
  cd /workspaces/finance-game && <command> "
```

Running opencode inside the Codespace = **free** on two axes:
- **Codespace:** free for personal accounts (120 core-hours/month) — there was also a separate `ai-user074` account dedicated to this so usage stayed in-budget.
- **Models:** opencode's free models cost nothing; the Codespace just provides compute for builds.

Edits were applied by piping base64-encoded files in (`echo '<b64>' | base64 -d > path`) or Python scripts over the SSH channel (raw heredocs break on Rust/Kotlin special chars — quotes, backticks, `'?'` in `.split('?')`, `${}` interpolation). All multi-line content travelled base64-encoded; simple one-liners used `sed`/`python3 -c`.

### 1.4 Toolchain of record

| Tool | Version / location |
|---|---|
| Rust | rustup `stable-x86_64-unknown-linux-gnu` (pinned to 1.98.1 in CI to match) |
| Cargo target for Android | `aarch64-linux-android` (JDK 25, LLVM 18 host; NDK r27c clang `aarch64-linux-android35-clang`) |
| Android SDK | build-tools 35.0.0, platforms android-35, cmdline-tools |
| Gradle | 9.7.1 (sdkman), Kotlin 2.4.0, AGP 8.7.0, Compose BOM 2024.10.00 |
| Node | (frontend) `npm run build` → `frontend/dist`, embedded via `rust-embed` |

---

## 2. Architecture (final state)

```
┌──────────────────────────────────────────────────────────────┐
│  Rust binary finance-game-cli (Loco 1.1 + axum)               │
│  src/{app, db_backend, ledger, statement, sync_engine, ...}   │
│  src/controllers/*  (banks, cards, incomes, expenses, ...)    │
│  src/models/*       (SeaORM entities)                         │
│  frontend/dist ──rust-embed──► served by the same process     │
│  libfinance_game.so (cdylib) ──JNI──► android_bridge.rs       │
└────────┬──────────────────────┬────────────────────┬──────────┘
         │                      │                    │
   libsql (server)        stock SQLite        PWA (browser)
   sea-orm-turso          (Android)           IndexedDB queue
```

- **One SQLite file per DB**: auth DB (`*_loco.sqlite`) and finance DB (`*.sqlite`) are separate files; `app.rs` refuses to boot if both resolve to the same path (commit-level guard). **libsql (server, vendored `sea-orm-turso` crate) vs stock SQLite (Android, `libsqlite3-sys` bundled)** — identical file format, so databases move freely between targets; `src/db_backend.rs::open_finance` abstracts both. Replication between devices is the app-level sync protocol (`sync_log` changelog + `/api/sync` push/pull), **not** libsql embedded replicas.
- **Ledger layer** (`src/ledger.rs`): incomes/expenses/assets/investments/FDs are *linked* to a bank/card via `bank_id`/`credit_card_id`; booking moves the real balance exactly once (relative `UPDATE`). Card repayments and **transfers** are deliberately *not* expenses/incomes (see §4.8) so they never double-count spending.

---

## 3. Lifecycle — Phase by Phase (the 36 commits)

Dates are commit dates; work was done in the Codespace throughout (devcontainer + sshd since Oct 10).

### Phase 0 — Original idea (2026-09-26)
- `f4a444e` **Finance Forge: gamified finance PWA** — Clash-of-Clans-style personal-finance game: village = net worth, buildings = banks/assets, troops = expenses. Single statically-linked binary, Caddy for HTTPS, Oracle Cloud Free Tier.
- `2442524`, `88ff986` — README/context docs, `DEPLOY.md`, `TODO.md`, `scripts/smoke.sh` (the end-to-end harness that survived the whole project).

### Phase 1 — Pivot to real finance (2026-10-01)
- `58c6aaa` **refactor: replace game engine with finance wallet PWA** — the gamification was dropped; the same stack became a real wallet.
- `df6d10b` — platform-adaptive shell (Windows desktop + Android web-app shell).
- `27d7579` — **account-linked cash flow, calendar analytics, debts, theming**. This is why the ledger layer exists: income/expense rows carry `bank_id`/`card_id`, so statements and analytics could attribute money movement.

### Phase 2 — Ledger core (2026-10-06)
- `e27d7b7` — **ledger system, depreciation engine, buy list, design tokens**.
- `3e8c52e` — GitHub Actions release-build workflow; `5f5138f` commit `Cargo.lock` for reproducible CI; `7e84f9a` pin Rust 1.98.1 to match the Codespace toolchain (single source of truth for builds).
- `8b045cb` — **vendored patched sea-orm 2.0.4** (`vendor/sea-orm`) because sqlx-sqlite's boxed Date/Time variants conflicted with sea-query 1.0 (5× E0308). This fork is load-bearing — `[patch.crates-io] sea-orm = { path = "vendor/sea-orm" }` in `Cargo.toml`.

### Phase 3 — UI system (2026-10-07 → 10-08)
- `77fe9a9` — notes phase 1, buy-list + depreciation UI, verified **119/0**.
- `9a6cea1` (R-041) — UI consistency + density + 12 themes + ledger trail.
- `18f6195` (R-042) — full per-theme redesign via the `ui-ux-pro-max` skill (the skill system itself: banner/brand/design skills under `.opencode/skills/` shipped alongside).
- `27e5d08` (R-043) — bank/card statement pages (running balances walked backwards from stored balance), font consistency + font picker.

### Phase 4 — Money correctness (2026-10-09 → 10-11)
- `66a0078`, `7c63dfa` (R-044) — **card repay + debt top-up, txn fix, liabilities, quick-add, fixed-costs, validation**. Card repay is a bank→card *transfer*.
- `b98eaa2` (R-049) — Keep-parity notes: reminders, reorder, wallet links, no-sync-badge, auth redirect, URL fix.
- `4692397` — buy-list banks envelope crash (blank modal), label hardening.
- `c44762a` (R-047 follow-up) — install section always visible + show-again.
- `a7cf998` (R-050) — **backup export + restore** (full-DB JSON export/import; migrations make cross-device restores safe).

### Phase 5 — Repayment correctness (2026-10-15 → 10-16)
- `43227df` (R-054) — **card repayment is a bank→card transfer, not an expense**: the purchase was already booked when the card was charged; recording repayment as an expense double-counted spending in lists/summaries/analytics. Repayments live in `card_repayments` and never touch the expenses ledger.
- `402033f` (R-054 UI) — repay entry point on the card statement page.

### Phase 6 — Android engine swap (2026-10-19)
- `fd92cdf` (R-056) — **android db-backend swap**: Android uses stock SQLite (same file format) because the libsql C core doesn't cross-compile cleanly and buys nothing on-device; `db_backend.rs` gains cfg-gated `FinanceDb` (`DatabaseConnection` on Android, `TursoConnection` elsewhere) so call sites stay target-agnostic. Turso initialiser gated off on Android (finance DB opened by server bootstrap instead).

### Phase 7 — This session (2026-10-30): build fixes → APK → transfers → releases

#### 7.1 Unblocking the build
Restarting in the Codespace surfaced three compile errors (the repo had drifted):
1. `Migrator::up` needs `sea_orm_migration::MigratorTrait` in scope.
2. **Type mismatch**: `Migrator::up(&db)` requires `&DatabaseConnection: IntoDatabaseExecutor`; the server's `TursoConnection` doesn't implement `IntoDatabaseExecutor` (sea-orm-migration is coupled to `DatabaseExecutor`/`DatabaseConnection`). **Fix:** unified `open_finance` onto `sea_orm::Database::connect` returning `DatabaseConnection` (Turso files are SQLite-compatible; the win is one code path on both targets).
3. `schema_db.clone().await.ok()` — `TursoConnection` isn't a future; `.ok()` is for `Result`. Removed.

Plus: `backup.rs` expected `&TursoTransaction` (updated to `&DatabaseTransaction`); `turso_db.rs` used `FinanceDb::connect` (no such assoc fn — now `crate::db_backend::open_finance(.., false)` in both cfg branches).

#### 7.2 `cargo fmt` module-resolution failure
`cargo fmt --all` failed with *"failed to resolve mod `android_bridge`"* even though `#[cfg(target_os = "android")] pub mod android_bridge;` is in `lib.rs` — rustfmt resolves modules regardless of cfg. The M2 Android shell work had never created `src/android_bridge.rs`. A minimal JNI stub + `pub mod server_control;` declaration fixed fmt. Lesson: **keep placeholder module files for every declared module, or rustfmt breaks**.

#### 7.3 M2 — Android APK shell (Kotlin/Jetpack Compose, best practice)
Created `android/app/` from scratch:
- **Gradle**: `settings.gradle.kts`, root `build.gradle.kts` (AGP 8.7.0, Kotlin 2.0.21, Compose plugin, KSP), `app/build.gradle.kts` (compile/target SDK 35, minSdk 26, `compose = true`, `abiFilters = arm64-v8a`, release minify+shrink), `gradle.properties` (`android.useAndroidX=true` — required, or the AAR-metadata check fails), `proguard-rules.pro`.
- **Manifest**: `INTERNET`, `ACCESS_NETWORK_STATE`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC`, `POST_NOTIFICATIONS`, `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, `WAKE_LOCK`; `<service ServerService foregroundServiceType=dataSync>`, `BootReceiver`, FileProvider.
- **Kotlin**: `MainActivity` (shows live IP + `http://<ip>:5155` and `127.0.0.1:5155`, start/stop button), `ServerService` (low-importance notification channel, `START_STICKY`, extracts binary + config from assets, runs it as subprocess, logs via logcat tag `FintrackServer`), `RustServer` (JNI object), `FintrackApp` (WorkManager config), `BootReceiver` (autostart on boot), `CardRepayModal` (Compose dialog: amount + optional bank source, `@OptIn(ExperimentalMaterial3Api::class)` for `ExposedDropdownMenuBox`).
- **Rust JNI bridge** (`src/android_bridge.rs`): `#[no_mangle] pub extern "system" fn Java_com_fintrack_RustServer_*` for `startServer/stopServer/isRunning/getStatus` (sets env vars, tracks running state atomically).
- **Native libs**: `libfinance_game.so` (cdylib, from `cargo build --release --target aarch64-linux-android`) placed under `jniLibs/arm64-v8a/`, plus the full `finance-game-cli` binary as an asset (the subprocess approach actually runs this — see §4.7.4).
- **Icons/theme**: adaptive launcher icons (`mipmap-anydpi-v26`), `values/{strings,colors,themes}.xml`, `xml/file_paths.xml`.
- Build gotchas hit and fixed in order: missing `local.properties` (create with `sdk.dir=/home/codespace/android-sdk`), missing `android.useAndroidX=true`, missing launcher icons (AAPT link error), duplicate `CardRepayModal.kt` files (one in `com/fintrack/`, one in `com/fintrack/ui/` — delete the wrong one), `.split('?')` quote-stripping in heredocs (start using base64 pipe), ephemeral `/tmp` losing the extracted NDK between sessions.
- **Result**: `gradle assembleDebug` → `app-debug.apk` (22.4 MB debug-signed).

#### 7.4 The server-in-app problem → subprocess design
First APK embedded only the JNI stub: the "server on" toggle flipped a flag but **nothing listened** (JNI can't easily drive Loco's `cli::main` — it parses argv, loads config, runs migrations). The fix that shipped:
- Bundle the real `finance-game-cli` binary in `assets/`, extract to `filesDir` on first launch (`setExecutable(true)`).
- `ServerService` launches it via `ProcessBuilder(binary, "start", "-e", "development", "-p", port, "-b", "0.0.0.0")` with `DATABASE_URL`, `PORT`, `BINDING=0.0.0.0`, `LOG_LEVEL=debug` env vars, working dir = `filesDir`, output streamed to logcat; process liveness checked after 5 s.
- Config: extract `config/{development,production}.yaml` from assets into `filesDir/config/` (the binary resolves config relative to cwd; `embedded.rs::ConfigAssets` also embeds them so Android has an on-disk fallback path).
- Notification text updated to `Running on 0.0.0.0:<port>`; `MainActivity` computes the device's LAN IPv4 (`NetworkInterface`) and displays both URLs.

#### 7.5 Server control endpoints (`src/server_control.rs`)
Was an empty file. Implemented `GET /api/server/status` → `{running, exposed, port}` and `POST /api/server/toggle` `{exposed?: bool}` → status, registered in `app.rs` as `crate::server_control::routes()` (the missing `crate::` prefix was the E0433 — `app.rs` is not `lib.rs`, so bare `server_control::` doesn't resolve). Cloudflare Tunnel itself is **deferred** (M3): existing server stays; tunnel toggle endpoint exists for later.

#### 7.6 R-057 — Account-to-account transfers
New accounting-correct transfer feature (web + API + sync):
- **Migration** `m20261030_000011_transfers.rs`: `transfers` table (`from_bank_id`, `to_bank_id`, `amount`, `currency`, `transfer_date`, `description`, sync fields).
- **Model** `src/models/transfers.rs` (+ registered in `models/mod.rs`).
- **Controller** `src/controllers/transfers.rs` (registered in `controllers/mod.rs`, routes in `app.rs`): `POST /api/transfers` validates (distinct accounts, amount > 0, both banks owned by user), then **one transaction**: `adjust_bank(from, -amt)`, `adjust_bank(to, +amt)`, insert transfer row. `DELETE /api/transfers/{id}` reverses both legs. **No income/expense rows are ever written** — a transfer is neither. (Same pattern as card repay R-054.)
- **Sync**: `"transfers"` added to `SYNC_ENTITIES` (array size 8→9).
- **Frontend** `TransfersPage.vue` (route `/transfers`): list of transfers (from → to, date, description, amount via `formatMoney`), create modal (from/to `IonSelect` over the user's banks with live balances, amount, optional description); refreshes bank list + summaries after create.
- Verified end-to-end against the dev server: Bank A 10000→7000, Bank B 5000→8000 for a 3000 transfer; balances reconcile; smoke unchanged at **181/0**.

#### 7.7 Releases (both GitHub accounts)
- Tag `v1.0.0-experimental`, cut from master `0c3d538`.
- Assets: `app-debug.apk` uploaded to **both** `ai-user074/finance-game` and `Mohit-Panaliya/finance-game` releases (each with its own PAT `gh auth login`). APK re-uploaded with `--clobber` after the subprocess fix and again after R-057.
- `.gitignore` extended (`android/.gradle/`, `android/app/build/`, `android/local.properties`, `.opencode/`) so build artifacts/tooling never enter the repo; `local.properties` (machine-specific `sdk.dir`) deliberately untracked.

#### 7.8 Deployment
- `deploy.sh` (repo root): `build` = `npm run build` in frontend + `cargo build --release`; `start` = `nohup ... start -e production -b $BINDING -p $PORT` with PID file + health-wait (`/_health`). Rebuilt and restarted on the Codespace; health OK, transfer endpoint live.
- **Production (`game.brightive.shop`) intentionally untouched** — per direction, the first cloud project keeps running unchanged; this version is an experiment treated as a separate project (its own DB, its own APK). Nothing was decommissioned.
- Android packaging note: `android/local.properties` should point `sdk.dir` at the Codespace SDK (`/home/codespace/android-sdk`) or set `ANDROID_HOME` for the gradle invocation.

---

## 4. Verification Discipline (every phase)

Nothing was called "done" on edit — only on command output:

| Gate | Command | Result |
|---|---|---|
| Format | `cargo fmt --all -- --check` | PASS (after creating `android_bridge.rs`) |
| Type-check (host) | `cargo check --quiet --lib` | PASS |
| Type-check (Android) | `cargo check --lib --target aarch64-linux-android` | PASS |
| Unit tests | `cargo test --quiet --lib` | 6/6 PASS |
| Release build (host) | `cargo build --release` | PASS (~2m07s) |
| Release build (Android) | `cargo build --release --target aarch64-linux-android` | PASS (~2m23s) |
| APK | `gradle assembleDebug` | BUILD SUCCESSFUL, 22.4 MB |
| E2E smoke | `bash scripts/smoke.sh http://127.0.0.1:5155` | **181 passed, 0 failed** (stable since pre-R-057) |

Smoke hygiene to remember: pkill against the server's own pattern kills the SSH channel too (exit 255) — kill by PID from `ps aux` instead; `/tmp/opencode/` (logs) must be `mkdir -p`'d first on a fresh session; `cargo` needs the full rustup path prepended to `PATH` in non-interactive shells.

---

## 5. Repo / Release Map

| Remote | Role |
|---|---|
| `ai-user074/finance-game` (origin, PAT `~/.ai_user_pat`) | Primary Codespace repo; releases uploaded with this account |
| `Mohit-Panaliya/finance-game` (upstream, second PAT) | Mirror; identical master + tag + release asset |
| `Mohit-Panaliya/finance-game` (original) | Where the project began (Sep 26); `adb`/`git` wiring kept as `upstream` |

Release: **https://github.com/Mohit-Panaliya/finance-game/releases/tag/v1.0.0-experimental** (and the `ai-user074` mirror). Direct APK: `.../releases/download/v1.0.0-experimental/app-debug.apk`.

---

## 6. What's Left (explicitly deferred)

- **M3 Cloudflare Tunnel** — toggle/status endpoints exist; actual `cloudflared` embedding + FGS notification action deferred until the existing-server phase ends. Keep using the current server meanwhile.
- **M4 Sync conflict UX** — sync works (`sync_log` push/pull); per-entity "ask user to override on conflict" UI is deferred. All devices are peers (phone is primary, but every device runs the same binary + feature set).
- **M5** — no decommissioning; cloud project stays live; this line stays experimental until promoted.

---

## 7. Reproduce the Workflow (from scratch)

```bash
# Host: GitHub CLI + PAT for the Codespace account
export PATH=/home/ubuntu/bin:$PATH
GH_TOKEN="$(cat ~/.ai_user_pat)" ~/bin/gh codespace ssh -c urban-sniffle-7vggqgjg6vwphwpp4

# In Codespace:
export PATH=/home/codespace/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/bin:$PATH
cd /workspaces/finance-game

# opencode (free models) does the editing; every claim is verified by output:
cargo fmt --all -- --check
cargo check --quiet --lib
cargo test --quiet --lib
cargo build --release
nohup ./target/release/finance-game-cli start -e development -p 5155 > /tmp/server.log 2>&1 &
bash scripts/smoke.sh http://127.0.0.1:5155   # expect: 181 passed, 0 failed
pkill by PID (ps aux | grep finance-game-cli)

# Android (NDK must be extracted first — /tmp is ephemeral):
mkdir -p /tmp/opencode && unzip -o /home/codespace/android-sdk/ndk.zip -d /tmp/opencode
export PATH=/tmp/opencode/android-ndk-r27c/toolchains/llvm/prebuilt/linux-x86_64/bin:$PATH
export ANDROID_NDK_HOME=/tmp/opencode/android-ndk-r27c ANDROID_NDK_ROOT=/tmp/opencode/android-ndk-r27c
export CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER=$ANDROID_NDK_HOME/toolchains/llvm/prebuilt/linux-x86_64/bin/aarch64-linux-android35-clang
export CC_aarch64_linux_android=$CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER
cargo build --release --target aarch64-linux-android --bin finance-game-cli
cargo check --lib --target aarch64-linux-android
cp target/aarch64-linux-android/release/finance-game-cli android/app/src/main/assets/
echo 'sdk.dir=/home/codespace/android-sdk' > android/local.properties
cd android && ANDROID_HOME=/home/codespace/android-sdk gradle assembleDebug

# Release (per account):
gh release create v1.0.0-experimental --repo ai-user074/finance-game \
  --title 'Fintrack v1.0.0 (Experimental)' \
  android/app/build/outputs/apk/debug/app-debug.apk
gh release upload v1.0.0-experimental <apk> --repo Mohit-Panaliya/finance-game --clobber
```

*Document generated from the full commit history (36 commits, 2026-09-26 → 2026-10-30) and the Oct-30 working session on Codespace `urban-sniffle-7vggqgjg6vwphwpp4`.*
