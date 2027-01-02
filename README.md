# Systemless Root + Banking & Google Wallet on Android 17 (HyperOS 4)

A complete, reproducible guide to running **KernelSU (Jailbreak / late-load mode)** with **Zygisk Next**, **Vector (LSPosed successor)**, **Hide My Applist**, and **Core Patch N** — completely systemless, with no boot image modification, while keeping banking apps (e.g. Revolut) and Google Wallet working.

> [!NOTE]
> Everything below was verified on a real device on **Android 17 / HyperOS 4**. Software changes fast — always check the latest releases and verify SHA256 checksums before flashing.

---

## Tested Environment

| Component | Version / Details |
| --- | --- |
| **Device** | Xiaomi 15 Ultra (`25010PN30G`, `xuanyuan_eea`) |
| **OS / Build** | Android 17 / HyperOS 4 (`CP2A.260605.016` / `OS4.0.9.0.XOAEUXM`) |
| **Kernel** | `6.6.118-android15-8-g0908354dac1b-ab16143355-4k` |
| **Root** | `KernelSU v3.3.2 (32767-7)` — `LKM`, `Working [Jailbreak mode]` |
| **SELinux / Seccomp** | `Enforcing` / `Filter` |
| **Zygisk** | `Zygisk Next v1.5.3 (880-22a1bf5-release)` |
| **Xposed Framework** | `Vector v2.2 (3080-88f8e1fa-JingMatrix-Vector)` (API 102) |
| **App-List Hiding** | `Hide My Applist v3.8.3-520` (`3.8.3.r520.9605640`, API 101) |
| **Optional Patcher** | `Core Patch N v1.1-a17fix` (forked workaround for `Vector#1134`) |

---

## Architecture Overview

```mermaid
flowchart TD
    Z["ExtractKit (com.extractkit.app) — CVE-2026-97935 + kopatch -> finit_module"] --> A["KernelSU LKM (Jailbreak / Late-Load Mode)"]
    A --> B["Zygisk Next v1.5.3"]
    B --> C["Vector v2.2 (Xposed / libxposed API 102)"]
    C --> D["Hide My Applist v3.8.3 (hooks system_server)"]
    C --> E["Core Patch N (optional, hooks PackageManagerService)"]
    A --> F["UMOUNT modules by default + Hide SELinux modification"]
    D --> G["HideKSU blacklist template -> Banking & Wallet apps"]
    F --> G
```

### Key Concept: Jailbreak (Late-Load) Mode
- **No boot image or `/system` modifications.** KernelSU LKM is injected after boot.
- **Always use Soft Restart** when installing, updating, or toggling modules — it restarts Zygote/userspace **without** losing your active KernelSU state.
- A **full reboot** clears the active root state (modules stay safely stored in `/data/adb/` until you re-run your late-load setup).
- **LSPatch is not enough** for system-level modules like Hide My Applist: LSPatch is an app-level patcher and cannot hook `system_server`. You need **Zygisk Next + Vector**.

---

## Step 0: Gaining Root with ExtractKit (Late-Load / Jailbreak Mode)

Instead of unlocking the bootloader or flashing a patched `boot.img`, root is obtained after boot using **ExtractKit** (`com.extractkit.app`) — an on-device ARM64 kernel profiling and exploit-chain tool that late-loads **KernelSU**.

> [!WARNING]
> Kernel exploits directly manipulate live kernel memory. Wrong offsets or an incompatible CVE chain can trigger a kernel panic (reboot) or instability. Because it runs in **late-load** mode, a reboot clears the active root state without leaving `/system` or boot partitions modified.

### 1. Prerequisites
- **Developer Options & Wireless Debugging:** Enable **Developer Options** (tap Build number / OS version 7 times in Settings), turn on **Wireless Debugging** (keep Wi-Fi connected).
- **Shizuku** (e.g. [`Shizuku-Next`](https://github.com/rushiranpise/Shizuku-Next)): Pair with Wireless Debugging and start it — ExtractKit uses this `uid=2000` shell to push and execute the selected exploit chain, then hands off to `ek_finalize.sh` to load KernelSU and restore `SELinux: Enforcing`.
- **KernelSU** app installed so ExtractKit can locate and load its module/manager.
- **No `boot.img` needed for supported kernels:** ExtractKit includes built-in profiles. Just check **`内核适配`** — if it already says **`已适配`**, you can skip straight to trying the CVE chains. *(Only use **`标定`** with a stock `boot.img` if your kernel isn't already calibrated.)*

### 2. Kernel Adaptation (`内核适配`)
ExtractKit ships with built-in kernel profiles — on this Xiaomi 15 Ultra (`6.6.118-android15-8-g0908354dac1b-ab16143355-4k`), **`内核适配`** already showed **`已适配`** out of the box with no manual `boot.img` calibration needed. *(If your device isn't pre-adapted, import its matching stock `boot.img` under the **`标定`** tab — note that `找包` only indexes Honor kernels.)*

### 3. Choosing a Working CVE Chain (`执行链路`)
Different kernel builds patch different vulnerabilities, so it often takes trying several chains to find one that works cleanly without panicking. Here are the **6 exploit chains** in this ExtractKit build:

| CVE | Mechanism (from ExtractKit UI) | Status on This Build |
| --- | --- | --- |
| `CVE-2026-53361` | `AF_UNIX` GC out-of-bounds write → overwrite `cred` | Alternative |
| `CVE-2026-99491` | `tracefs` trigger · fake `input_dev` · OOB write `cred` | Alternative |
| `CVE-2026-99235` | `tracefs hist` fake event · arbitrary kernel write `cred` | Alternative |
| `CVE-2026-143204` | `purge` frees parent-referenced `skb` · 32-bit sub write `cred` | Alternative |
| `CVE-2026-98260` | POSIX timer UAF · fake `k_itimer` `cred` | Alternative |
| **`CVE-2026-97935`** | **`named-trigger` UAF · arbitrary kernel write `cred`** | **✅ Working** |

### 4. ExtractKit Configuration (Verified Working)
- **执行链路 (Exploit chain):** `CVE-2026-97935`
- **更换装载器 (Loader):** `kopatch → finit_module`
- **安全模式 (Safe mode):** `已有模块保持启用` *(keep existing modules enabled)*
- **根管理器 (Root manager):** `手动 · KernelSU` *(Manual · KernelSU)* — **note:** the **Magisk** loader did *not* work on this build; only **KernelSU** succeeded.

Tap **`开始提权`** (Start privilege escalation). Once it succeeds, the top card switches to **`已提权`** (*`su 可用，点这里打开管理器`*), and **KernelSU** opens in **`Working [Jailbreak mode]`**.

> [!TIP]
> If a CVE chain causes a **panic / reboot**, don't worry — that's normal when probing kernels. Just let the phone boot back up, restart **Shizuku**, and try the next CVE chain.

### Recovery After Any Full Reboot (Nothing Is Lost)
Your KernelSU modules and HMA config stay saved in `/data/adb/` and app data:
1. Start **Shizuku-Next** (via Wireless Debugging).
2. Open **ExtractKit** and tap **`开始提权`** (same `CVE-2026-97935` + `kopatch → finit_module` + `手动 · KernelSU`).
3. If Zygisk/Vector hooks aren't active yet, do **one Soft Restart** in KernelSU. *(You do **not** need to re-flash modules or redo `HideKSU`.)*

### How to Undo Everything
- **Temporary off:** Just do a normal **full reboot** — Jailbreak root vanishes immediately.
- **Full cleanup:** While rooted, uninstall **Vector** and **Zygisk Next** in **KernelSU → Module**, then reboot and uninstall the apps normally.

---

## Step 1: Configure KernelSU Settings

In **KernelSU → Settings**, confirm these are enabled:

- **Kernel umount:** `ON`
- **Hide SELinux modification:** `ON`
- **Umount modules by default:** `ON` *(ensures every app without explicit Root automatically gets `UMOUNT`)*
- **Soft restart instead of reboot:** `ON` *(forced on automatically in Jailbreak mode)*

In **KernelSU → Superuser**, only grant **ROOT** to apps that genuinely need it (e.g., `Hide My Applist`, `Shizuku-Next`, `Termux`). Everything else stays `UMOUNT`.

---

## Step 2: Install Zygisk Next & Vector (Systemless)

Download the official releases and verify their SHA256 hashes:

| Module | Source | Release | SHA256 |
| --- | --- | --- | --- |
| **Zygisk Next** | [`Dr-TSNG/ZygiskNext`](https://github.com/Dr-TSNG/ZygiskNext/releases) | `Zygisk-Next-1.5.3-880-22a1bf5-release.zip` | `186a0a26c9fcb895af1954b42de831433c23d72d1bd0758b986069154359db67` |
| **Vector** | [`JingMatrix/Vector`](https://github.com/JingMatrix/Vector/releases) | `Vector-v2.2-3080-Release.zip` | `9ee8323575d615f7b3f1076ff60b2a63a49390ef11881b52632311a37f6f79cc` |

> [!IMPORTANT]
> Why **Zygisk Next v1.5.3** and **Vector v2.2**?
> - **Zygisk Next v1.5.3** adds explicit **Android 17 QPR3** compatibility, deadlock fixes, and 16 KB page-size fixes.
> - **Vector v2.2** is the actively maintained successor to legacy LSPosed (`LSPosed/LSPosed` stopped public releases at v1.9.2). It supports Android 8.1–17, libxposed **API 102**, and fixes the `XResources` / `system_server` `findClass` bug from v2.1.

### Flash Order
1. Open **KernelSU → Module → Install** and flash **`Zygisk-Next-1.5.3-880-22a1bf5-release.zip`**.
2. Flash **`Vector-v2.2-3080-Release.zip`**.
3. Perform a **Soft Restart** from KernelSU.
4. *(If you use Shizuku)* **Re-start `Shizuku-Next`**, since soft restart stops the Shizuku process.

### Verify Installation
- In **KernelSU → Module**:
  - **Zygisk Next** shows: `[✅zygote, Root: ✅KernelSU (32767), ZL]`
  - **Vector** has no app-drawer icon (it's a parasitic manager). Tap **Action** on Vector in KernelSU (or tap the **`Vector loaded`** notification) to open **Vector Manager**.
- In **Vector Manager → Home**: status should show **Active** (`2.2 (3080) · API 102`).

---

## Step 3: Enable Hide My Applist (HMA)

1. Open **Vector Manager → Modules → Hide My Applist**.
2. Toggle it **ON**.
3. Ensure **`System Framework` (`system_server` / `android`)** is enabled in its scope.
4. Open **Hide My Applist** — the top card should turn green and show:
   - **`Module Activated [3.8.3-520]`**
   - **`System service running [104]`**

*(If you don't see `System service running`, do one more **Soft Restart** from KernelSU and reopen HMA.)*

---

## Step 4: Hide Root & Tooling Apps from Banking / Wallet

In **Hide My Applist → Template manage → Create a blacklist template**, name it **`HideKSU`**.

### 1. Apps to hide (*invisible apps*)
Banking and anti-fraud SDKs scan for root managers, Xposed/patch tools, and terminal apps:

- **KernelSU** (`me.weishu.kernelsu`)
- **Hide My Applist** (`com.tsng.hidemyapplist`)
- **LSPatch** (`org.lsposed.lspatch`)
- **Shizuku-Next** (`moe.shizuku.privileged.api`)
- **Termux** / **Termux:API** / **Termux:X11** (`com.termux`, `com.termux.api`, `com.termux.x11`)
- **HMA-Addon** (`cc.meteormc.hmapro`) — *if still installed*

### 2. Target apps (*apply template to*)
Enable `HideKSU` for your sensitive apps (in **Template settings → Applied to** or **App manage**):

**High priority (financial / payment):**
- Revolut (`com.revolut.revolut`)
- BT Pay (`ro.btrl.pay`)
- Google Wallet (`com.google.android.apps.walletnfcrel`)
- Alipay (`com.eg.android.AlipayGphone`)
- PayPal (`com.paypal.android.p2pmobile`)
- eToro (`com.etoro.openbook`)
- Freetrade (`io.freetrade.android`)

**Medium priority (if any flag integrity/root):**
- NFC transit apps (e.g., My Navigo Tickets, IDF Mobilités)
- Ride-hailing / carrier wallets (e.g., Uber, MyLebara)
- Anti-cheat games

3. Go back out of **Template settings** to save.
4. **Force-stop** (or swipe from Recents) each target app before testing it.

---

## Troubleshooting & Known Issues on Android 17

### 1. `HMA-Addon` makes HMA falsely show `Module Not Activated`
- **Symptom:** After enabling `HMA-Addon v1.0.1` (`cc.meteormc.hmapro`) in Vector, HMA switches to a Miuix UI and displays `Module Not Activated` / `System service version: Unknown`.
- **Actual cause:** HMA's system service *is* still running (verified in HMA's **Logs** tab: `HMA-Service: Hooks installed`, `AppsFilterHookForTPlus`). `HMA-Addon`'s `ModuleStatus.kt` reflects the first `boolean` field on `icu.nullptr.hidemyapplist.MyApp`, which mismatches HMA `3.8.3-520` and falsely reports `Disabled`.
- **Fix:** Disable **`HMA-Addon`** in **Vector Manager → Modules**, swipe HMA away from Recents, and reopen it to restore HMA's native UI and accurate status card.

### 2. `Core Patch N` shows `Unable to connect to Xposed service` (`Vector#1134`)
- **Symptom:** Vector logs show `Loaded module org.lsposed.corepatch successfully`, yet opening Core Patch N displays `Unable to connect to Xposed service`.
- **Actual cause:** Known open upstream bug **`JingMatrix/Vector#1134`** on **Android 17 (`CP2A.260605.016`)** — `VectorService.registerReceivers()` never runs, so the `libxposed` `IXposedService` binder is never delivered to API 101/102 companion apps. *(HMA is unaffected because it uses its own binder service.)*
- **Why defaults don't save you:** Core Patch N (`N-1.1`) disables invalid-signature bypass by default, so without the UI you can't toggle options on.
- **Workaround:** Fork [`LSPosed/CorePatch`](https://github.com/LSPosed/CorePatch) (e.g., [`mihai2mn/CorePatch`](https://github.com/mihai2mn/CorePatch)) and:
  1. Add fallback-enabled defaults in `Config.kt` (`downgrade`, `bypass_min_sdk`, `bypass_verification`, `bypass_digest`, `disable_developer_verification`, `disable_hyperos_adb_install_restrictions`) wrapped in a `try/catch` around `prefs.getBoolean(...)`.
  2. Update `MainActivity.kt` to display which fallback hooks are active when `mService == null`.
  3. Build via **GitHub Actions** (`ubuntu-latest` — avoids ~1–1.5 GB of JDK/Android SDK on-device). If Maven Central returns HTTP `403` on the runner, add Google's mirror before `mavenCentral()` in `settings.gradle.kts`:
     ```kotlin
     maven { url = uri("https://maven-central.storage-download.googleapis.com/maven2/") }
     ```
  4. Uninstall the original Core Patch N *(different signing key)*, install the signed debug APK, enable it in **Vector Manager**, and perform a **Soft Restart** in KernelSU.
  - Once Vector fixes `#1134`, the normal toggle UI automatically takes over again.

### 3. `Shizuku` stops after a Soft Restart
- **Fix:** Open **Shizuku-Next** and start it again. Your KernelSU Jailbreak state stays active across soft restarts.

---

## Bonus: Running AI Agents On-Device (AGY Go + Debian 13 + Termux)

With this setup in place, the phone doubles as a self-contained mobile dev & automation box:

- **AGY Go (`io.github.kailian5922.agy_go`) — Debian 13 (`trixie`) container:** Runs Antigravity (`agy`) agents directly on-device with a full GNU `bash` environment, `apt`, `git`, `gh`, `curl`, `jq`, and ARM64 DBT — no PC required.
- **Native phone control (`phone` MCP):** Dual Shizuku + Accessibility backend lets agents read UI trees, take screenshots, tap/swipe/type, and launch apps on **isolated background virtual displays (2nd screen)** without interrupting your main screen. Finished artifacts (APKs, module ZIPs, Markdown guides) show up directly as one-tap delivery cards saved to `Download/AGY-Go/`.
- **Termux (full phone-wide root):** While AGY Go's container stays cleanly isolated, **Termux** has **ROOT** granted in KernelSU for host-level operations — and both `Termux` (`com.termux*`) and `Shizuku-Next` are hidden from banking/wallet apps by `HideKSU`.
- **Cloud builds without bloating the phone:** Instead of installing 1–1.5 GB of JDK/Android SDK on-device, agents can fork, patch, push, and trigger **GitHub Actions** straight from the phone using `gh`, then download and deliver the compiled APK (exactly how `CorePatch-N-1.1-a17fix-debug.apk` was built in ~2 minutes).

---

## Quick Verification Checklist

- [ ] ExtractKit shows `已提权` (`CVE-2026-97935`, `kopatch → finit_module`, `手动 · KernelSU`)
- [ ] KernelSU shows `Working [Jailbreak mode]`, `SELinux: Enforcing`
- [ ] `Umount modules by default` and `Hide SELinux modification` are `ON`
- [ ] `Zygisk Next 1.5.3` shows `[✅zygote, Root: ✅KernelSU (32767), ZL]`
- [ ] `Vector v2.2` Manager shows **Active**
- [ ] `Hide My Applist 3.8.3-520` shows **System service running**
- [ ] `HMA-Addon` is **disabled** (or ignored knowing the UI bug)
- [ ] `HideKSU` blacklist includes root/Xposed/terminal apps and is applied to banking & wallet apps
- [ ] Target apps were force-stopped after applying `HideKSU`

---

## Official Links

| Project | Official Repository | Purpose |
| --- | --- | --- |
| **ExtractKit** | [`Subtle-profound/ExtractKit`](https://github.com/Subtle-profound/ExtractKit) | On-device ARM64 kernel calibration & late-load exploit chains |
| **ExtractKit (English UI fork)** | [`mihai2mn/ExtractKit`](https://github.com/mihai2mn/ExtractKit) | English-translated UI fork (engines/scripts untouched, all 490 tests passing) |
| **KernelSU** | [`tiann/KernelSU`](https://github.com/tiann/KernelSU) | Kernel-based root manager (`Working [Jailbreak mode]`) |
| **Zygisk Next** | [`Dr-TSNG/ZygiskNext`](https://github.com/Dr-TSNG/ZygiskNext) | Standalone Zygisk implementation for KernelSU (Android 17 QPR3) |
| **Vector** | [`JingMatrix/Vector`](https://github.com/JingMatrix/Vector) | Modern LSPosed successor (libxposed API 102, Android 8.1–17) |
| **Hide My Applist** | [`Dr-TSNG/Hide-My-Applist`](https://github.com/Dr-TSNG/Hide-My-Applist) | System-level app-list hiding Xposed module |
| **Core Patch N** | [`LSPosed/CorePatch`](https://github.com/LSPosed/CorePatch) | Disable APK signature/downgrade checks |
| **Core Patch N (a17fix fork)** | [`mihai2mn/CorePatch`](https://github.com/mihai2mn/CorePatch) | Fallback defaults workaround for `Vector#1134` |
| **Shizuku-Next** | [`rushiranpise/Shizuku-Next`](https://github.com/rushiranpise/Shizuku-Next) | Enhanced Shizuku fork for ADB/system APIs & virtual displays |
| **Termux** | [`termux/termux-app`](https://github.com/termux/termux-app) | Terminal emulator with phone-wide KernelSU root |
| **AGY Go** | [`Kailian5922/agy-go`](https://github.com/Kailian5922/agy-go) | On-device Antigravity (`agy`) client with Debian 13 + `phone` MCP |

---

## Disclaimer
This guide is for educational and personal device-customization purposes. Always verify module sources and checksums, and remember that banking/security apps can update their detection logic at any time.
