> [!NOTE]
> **Latest Update:** The author is currently testing **macOS 27.3** compatibility and upcoming features — a new release is coming soon.

<div align="center">

<img src="assets/icon.png" alt="MacOverseas App Icon" width="96" />

# MacOverseas

<p>
  <b>English</b> · <a href="README.md">简体中文</a> · <a href="README.ja.md">日本語</a>
</p>

**Native macOS cross-region Apple ecosystem diagnostics & unlock launchpad.**

Read-only & password-free on launch · Built-in location & region engine · Native Liquid Glass UI · English / 简体中文 / 日本語  
Universal 2 (Apple Silicon & Intel) · Requires macOS 13+ (Liquid Glass enabled automatically on macOS 26+)  
<sub>※ <b>Apple Intelligence / Siri AI</b> and the <b>ChatGPT Extension</b> require <b>Apple Silicon (M-series)</b> due to Apple's hardware restrictions. Intel Macs support the other 6 SIP-free cross-region features (Apple News, International Apple Maps, Spotlight & Weather, etc.).</sub>

<p>
  <img src="https://img.shields.io/badge/macOS-13%2B%20%7C%20Liquid%20Glass%2026%2B-111827?style=flat-square&logo=apple&logoColor=white" alt="macOS 13+" />
  <img src="https://img.shields.io/badge/Arch-Apple%20Silicon%20%26%20Intel-2563EB?style=flat-square" alt="Universal 2" />
  <img src="https://img.shields.io/badge/Version-v1.2.3-EA580C?style=flat-square" alt="Version v1.2.3" />
  <img src="https://img.shields.io/badge/Languages-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%20%7C%20English%20%7C%20%E6%97%A5%E6%9C%AC%E8%AA%9E-7C3AED?style=flat-square" alt="Languages 简体中文 | English | 日本語" />
  <img src="https://img.shields.io/badge/License-MIT%20%2F%20Apache--2.0-16A34A?style=flat-square" alt="License" />
</p>

<p>
  <a href="https://github.com/yushu-ing/MacOverseas/releases/download/v1.2.3/MacOverseas-1.2.3-macOS-Universal.dmg"><img src="assets/btn-download.png" alt="Download Latest Release v1.2.3 (Universal 2 DMG)" width="368" /></a>
</p>

[📦 All Releases / ZIP](https://github.com/yushu-ing/MacOverseas/releases) · [🌍 Who Is It For?](#who-is-macoverseas-for) · [✨ 8 Scenarios](#8-cross-region-scenarios) · [🚀 Quick Start](#quick-start) · [🛡 Permissions & Privacy](#permissions-risks-and-privacy) · [💬 Feedback](#feedback-and-community)

<p>
  <a href="https://yushu.ing"><picture><source
    media="(prefers-color-scheme: dark)" srcset="assets/studio/yushu.svg#dark" /><img
    src="assets/studio/yushu.svg" width="24%" height="76" alt="Yushu Studio · yushu.ing" /></picture></a><a href="assets/qr-wechat.png"><picture><source
    media="(prefers-color-scheme: dark)" srcset="assets/studio/wechat.svg#dark" /><img
    src="assets/studio/wechat.svg" width="19%" height="76" alt="WeChat · QR Code" /></picture></a><a href="https://space.bilibili.com/82363089"><picture><source
    media="(prefers-color-scheme: dark)" srcset="assets/studio/bilibili.svg#dark" /><img
    src="assets/studio/bilibili.svg" width="19%" height="76" alt="Bilibili · @xiaoyuboi" /></picture></a><a href="https://x.com/xiaoyuboi"><picture><source
    media="(prefers-color-scheme: dark)" srcset="assets/studio/x.svg#dark" /><img
    src="assets/studio/x.svg" width="19%" height="76" alt="X · @xiaoyuboi" /></picture></a><a href="https://github.com/yushu-ing/.github/blob/main/profile/QQ.md"><picture><source
    media="(prefers-color-scheme: dark)" srcset="assets/studio/qq.svg#dark" /><img
    src="assets/studio/qq.svg" width="19%" height="76" alt="QQ · Channel & Contact" /></picture></a>
</p>

<img src="assets/preview-home-en.png" alt="MacOverseas main launchpad: Ready status, toolbar language toggle, and 8 cross-region Apple features" width="760" />

</div>

## Who Is MacOverseas For?

1. **Mac users outside the US / UK / CA / AU** *(Europe/EU, Japan, South Korea, Hong Kong, Taiwan, Singapore, New Zealand, and worldwide)*  
   Apple News & News+ are hidden on macOS everywhere outside those four countries. MacOverseas unlocks **Apple News** and other region-gated Apple services in one click **while keeping your native macOS UI language — with ZERO SIP changes and ZERO kernel extensions**.
2. **China Mainland (`CH/A`) Macs & travelers / expats in China**  
   Instant read-only diagnostics for hardware region codes, `countryd` Wi-Fi location locks, 6-axis proxy cleanliness, 13% Apple Intelligence model-download stall rescue, international Apple Maps (removing the AutoNavi/Amap map lock & restoring 3D / Look Around), and guided Apple Intelligence / ChatGPT Extension unlocking (Apple Silicon only; optional `csrutil enable --without kext` + `RegionSpoof.kext` **ONLY** for `CH/A` hardware).
3. **Security & Trust Boundaries Up Front**  
   - **100% read-only & password-free on launch** — no background daemon on startup, no telemetry, no analytics or ad SDKs.
   - **Non-China Macs (`LL/A`, `J/A`, EU, UK, etc.) NEVER install any kext and NEVER weaken SIP.**
   - **Open-source & verifiable (MIT / Apache-2.0)** — all privileged helper assets are SHA-256 pinned at build time and verified before and after elevation. Prefer not to run a prebuilt binary? Audit the code and build locally from source with `bash build.sh`.

> [!IMPORTANT]
> **macOS Gatekeeper says the app is "damaged" or from an "unidentified developer"?**  
> MacOverseas is free, open-source, and ad-hoc signed locally (not notarized with a paid Apple Developer ID), so Gatekeeper blocks first launch by default. **Starting with macOS 15, right-click → Open is no longer enough** — use either method below once:
> - **Method 1 (Terminal, fastest):** Drag the app into `/Applications`, then copy and run the command below *(Finder displays the localized name `MacOverseas` on English macOS, while the underlying `.app` bundle filename on disk is `Mac外区伴侣.app`)*:
>   ```sh
>   xattr -dr com.apple.quarantine /Applications/Mac外区伴侣.app
>   ```
> - **Method 2 (System Settings):** Double-click the app once and click **Done**, then open **System Settings → Privacy & Security**, scroll to the bottom, and click **Open Anyway** (or **Allow**) and authenticate.
> - **Upgrade note:** If you use optional desktop AI auto-paste (`⌘V`), uncheck and re-check `MacOverseas` under **Privacy & Security → Accessibility** after replacing the app with a newer build.

---

## Screenshots

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/preview-purity.png" alt="6-axis network purity diagnostics and 13% Apple CDN stall rescue" width="100%" /><br />
      <sub><b>6-Axis Network Purity (⌘K)</b><br />Egress consistency · Leak checks · 13% stall fix</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/preview-rollback.png" alt="Safe rollback and macOS upgrade preparation" width="100%" /><br />
      <sub><b>Safe Rollback & OS Prep (⌘8)</b><br />Restore location/country code · Remove kext</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/preview-macgps.png" alt="MacGPS companion card in the toolbar" width="100%" /><br />
      <sub><b>MacGPS Companion (⌘L)</b><br />Free map pinpicking · Shared restore backup</sub>
    </td>
  </tr>
</table>

---

## 8 Cross-Region Scenarios

No more weakening SIP just to open Apple News or International Maps, and no more brittle `wloc` HTTPS MITM certificates that break Siri:

| Scenario | Requirements | How It Works | Requires SIP Changes? |
|---|---|---|---|
| **Apple Intelligence / Siri AI** | **Apple Silicon only (no Intel)** + **macOS 15.1+** (Chinese / Japanese UI: **15.4+**) | `CH/A` hardware uses built-in `enableMacosAI` (`LL/A` region spoof) + one-click overseas location + non-CN Apple Account + TUN/PCC proxy | **China (`CH/A`) only** (Non-China Macs: **No**) |
| **Siri ChatGPT Extension** | **Apple Silicon only (no Intel)** + **macOS 15.2+** | Requires Apple Intelligence + OpenAI-supported egress region (avoid HK/CN) + process routing via TUN | Same as above |
| **Apple News & News+** | macOS 13+ | One-click US location & region switch via built-in engine (**keeps your native macOS UI language**) + proxy routing | **No SIP changes** |
| **International Apple Maps & 3D** | macOS 13+ | One-click switch to San Francisco for international map servers, 3D buildings, Look Around & overseas transit (removes AutoNavi/Amap lock) | **No SIP changes** |
| **Spotlight & International Weather** | macOS 13+ | Switches system region & `countryd` overseas + routes `*.smoot.apple.com` over proxy | **No SIP changes** |
| **iCloud+ Private Relay** | macOS 13+ | Non-Mainland-China (non-GCBD) iCloud+ primary account + allows `mask.icloud.com` / `*.apple-dns.net` | **No SIP changes** |
| **TV+ / Books / Podcasts / Music** | macOS 13+ | Switches **Media & Purchases** to a foreign Apple Account (keeps primary iCloud intact; note Apple's 90-day cooldown) | **No SIP changes** |
| **Safe Rollback & OS Upgrade Prep** | macOS 13+ | Restores original location, `countryd` code, map caches, and removes `CH/A` kext in one click before macOS / Beta updates | **No SIP changes** |

> [!TIP]
> **Works seamlessly with [MacGPS](https://github.com/chuupiAye/macgps):** Use **MacOverseas** for daily cross-region diagnostics and one-click unlocks. When you need free map pinpicking, Mainland/HK/TW GCJ-02 offset correction, or Apple/Google/Amap share-link parsing, open **MacGPS** directly from the toolbar (`⌘L`). Both apps share the exact same original restore backup at `/var/db/mac-location-preferences-probe/`.

---

## Quick Start

1. **Download & install:** Grab `MacOverseas-1.2.3-macOS-Universal.dmg` from the download button above (or get the `.zip` and SHA-256 checksums on **[Releases](https://github.com/yushu-ing/MacOverseas/releases)**), mount the image, and drag the app into `/Applications`.
2. **Launch read-only diagnostics:** Open the app after clearing Gatekeeper once. It runs a **100% read-only, password-free check** covering your chip, macOS version/Beta track, hardware region code (`CH/A` / spoofed / overseas), network purity, and readiness across all 8 Apple features.
3. **Language switching (English / 简体中文 / 日本語):** MacOverseas automatically follows your macOS system language (all global locales outside Chinese and Japanese default to **English**). Left-click the **`中/EN`** pill in the toolbar to hot-switch **简体中文 ↔ English** without restarting, or **right-click** it (or open **`…` More** / menu bar **Actions**) anytime to choose **日本語** or **Follow System Language**.
4. **Unlock Apple News, International Maps, or Spotlight & Weather:** **Zero SIP changes required.** Click the tile and run the built-in one-click overseas location switch.
5. **China Mainland (`CH/A`) Apple Intelligence & ChatGPT Extension (Apple Silicon only):** Open the **Apple Intelligence** tile, follow the built-in 3-step Recovery Mode guide to allow third-party kernel extensions (`csrutil enable --without kext` — keeps core SIP protections active), return to the app, and click **Install Region Unlock**. Need help tuning proxy or split-tunnel rules? Press `⇧⌘P` (**Let AI Fix It**) to generate a redacted diagnostic prompt for your local or web AI assistant.

---

## Key Highlights

- **Read-Only Diagnostics + 6-Axis Purity + 13% Stall Rescue:** Detects Apple Silicon (including under Rosetta), macOS version & Beta channel, hardware region code state, `eligibilityd` (`GREYMATTER` / `AMERICIUM`), `countryd` Wi-Fi locks, and legacy `wloc` HTTPS MITM interception. The toolbar **Purity** pill (`⌘K`) scores your egress `0–100` across 6 axes, detects when `updates.cdn-apple.com` is mistakenly routed through a slow proxy (causing Apple Intelligence downloads to stall at 13%), and lets you copy `DOMAIN-SUFFIX,cdn-apple.com,DIRECT` in one click.
- **Native Trilingual UI (`English / 简体中文 / 日本語`) & Multi-AI Handoff (`⇧⌘P`):** Follows your system language by default, with a dedicated **`中/EN`** Liquid Glass toolbar pill (left-click to toggle 简体中文 ↔ English; right-click or **`…` More** / **Actions** menu for **日本語** and **Follow System Language**). The 8-tile launchpad auto-collapses completed steps so you focus only on what's next. Automatically detects local desktop AIs (Antigravity, ChatGPT, Claude, T3 Code, Cursor, DeepSeek, Kimi, MiniMax, etc.) and web AIs, filling a redacted diagnostic prompt in your active UI language (**never auto-sends**).
- **Hardened Privileged Execution:** All embedded location helper and `enableMacosAI` payloads are SHA-256 pinned at compile time, verified both before and after elevation, and reject symlinks or extraneous files. The optional `CH/A` boot loader script is installed inside root-owned `/Library/Application Support/MacOverseas/` instead of writable `/usr/local/bin`.

---

## FAQ

<details>
<summary>Click to expand: Common troubleshooting & questions (System Settings Allow prompt / External boot drive / Serial & warranty / Timezone / macOS updates / 13% stall)</summary>

- **Don't see "Some system software requires your attention → Details…" or "Allow" in Privacy & Security?**  
  On macOS 15+, the legacy single **Allow** button was replaced by **"Some system software requires your attention before it can be used → Details…"**. If it isn't shown, verify: (1) you clicked **Install Region Unlock** inside MacOverseas first (the prompt only appears after `kmutil load` runs); (2) if System Settings was already open, quit it completely with **`⌘Q`** and reopen it; (3) you ran the two Recovery Mode steps in the **correct order** (set Reduced Security + allow user management of kernel extensions in Startup Security Utility *first*, **then** run `csrutil enable --without kext` in Terminal and reboot); (4) if you already approved it previously, the prompt disappears — simply reboot (first AuxKC rebuild may reboot twice automatically).
- **Why can't Apple Intelligence / Siri AI be enabled on an external boot drive?**  
  Apple enforces a system-level block (`EXTERNAL_BOOT_DRIVE`) preventing Apple Intelligence and the Siri ChatGPT Extension from activating on external macOS boot drives — even on native US Macs, completely independent of `RegionSpoof.kext`. Boot from your Mac's **internal SSD** for Apple Intelligence. The other 6 SIP-free features (Apple News, International Maps, Spotlight, etc.) still work normally on external boot drives.
- **Does this modify my hardware serial number, void my warranty, or break iOS apps on Mac?**  
  **Never modifies your serial number.** Every change is software-only, fully reversible via **Safe Rollback (`⌘8`)**, and does not affect hardware warranty. The **6 SIP-free scenarios** (Apple News, International Maps, Spotlight & Weather, Private Relay, TV+/Media, and Safe Rollback) have **zero side effects** and do not affect running iPhone/iPad apps on Apple Silicon. Only `CH/A` Apple Intelligence unlocking requires `csrutil enable --without kext` + Reduced Security (which temporarily prevents iOS/iPadOS apps from launching on Mac; you can uninstall the kext in Safe Rollback and switch back to Full Security + `csrutil enable` in Recovery Mode at any time).
- **Will switching overseas location change my timezone or affect other apps?**  
  MacOverseas only updates `locationd` simulated coordinates and the `countryd` country cache — it **never edits your timezone directly**. However, if **System Settings → General → Date & Time → Set time zone automatically using your current location** is enabled, macOS may switch to US Pacific Time based on the simulated location; disable that toggle and pick your local timezone manually. Only CoreLocation-aware apps (e.g., Weather "My Location", browser geolocation, Find My) observe the simulated coordinates; IP-only apps are unaffected, and you can revert in one click via **Safe Rollback**.
- **Will macOS updates break it? Should I disable automatic updates?**  
  No need to disable security updates. Minor point updates usually survive intact; before major macOS upgrades or Beta updates, open tile 8 (**Safe Rollback `⌘8`**) to restore original location/country settings (and uninstall the kext if applicable), then re-apply after updating.
- **Why does Siri only show the glowing edge border, or why is the Apple Intelligence model stuck at 13%?**  
  The glowing screen-edge animation is the standard Siri UI once base Apple Intelligence activates. For ChatGPT integration, enable the ChatGPT Extension under **System Settings → Apple Intelligence & Siri** over an OpenAI-supported egress region (avoid Hong Kong / Mainland China). Next-gen LLM Siri (`AMERICIUM / Linwood`) is still controlled by Apple server-side rollouts and requires an English system language. If the model download stalls at 13%, open **Purity (`⌘K`)** and copy `DOMAIN-SUFFIX,cdn-apple.com,DIRECT` so Apple's CDN connects directly at full speed.

</details>

---

## Permissions, Risks, and Privacy

<details>
<summary>Click to expand: Exact privileged file paths, side-effect disclosure, outbound endpoints, and IP redaction rules</summary>

### 1. When Does MacOverseas Request Admin Privileges & What Paths Change?

- **Startup & all diagnostics:** 100% read-only, **never asks for your admin password**.
- **Only when you explicitly click and confirm one of the actions below** will macOS display an authorization prompt:
  - **One-click overseas location / one-click restore:** Updates `/var/db/locationd` preferences and `/private/var/db/com.apple.countryd/countryCodeCache.plist` (automatically backs up your original files to `/var/db/mac-location-preferences-probe/` before the first write — do not delete that folder manually).
  - **China Mainland (`CH/A`) region unlock install / refresh / uninstall:** Writes or removes `/Library/Extensions/RegionSpoof.kext`, `/Library/Application Support/MacOverseas/region-kext-load.sh`, and `/Library/LaunchDaemons/com.local.regionkext.plist`.
  - **Legacy Apple CDN temporary hosts cleanup:** Removes only legacy marker lines from `/etc/hosts` left by older versions (since v1.1.0, MacOverseas never writes to `/etc/hosts`).

### 2. Risks & Side Effects

- Unlocking Apple Intelligence on China Mainland (`CH/A`) hardware requires enabling **Reduced Security → Allow user management of kernel extensions** and running `csrutil enable --without kext` in Recovery Mode. While active, **iOS / iPadOS apps cannot launch on your Mac**. To return to stock security, uninstall the kext via **Safe Rollback (`⌘8`)**, then switch back to **Full Security** in Recovery Mode's Startup Security Utility and run `csrutil enable`.
- Unlocking **Apple News, International Maps, Spotlight & Weather, Private Relay, and TV+/Media** requires **no SIP changes and has none of the side effects above**.
- Cross-region access to online services may be affected by Apple's Terms of Service, regional policies, or server-side changes. Always keep a **Time Machine backup** before changing system-level settings or upgrading macOS / Betas. Provided for personal learning and cross-region development/testing.

### 3. Network Requests & Privacy

- Zero telemetry, zero analytics SDKs, zero ads; no personal information is collected or uploaded.
- During read-only diagnostics, MacOverseas sends read-only requests solely to: `api.github.com` / `github.com` (reachability & star count), public Apple probe hosts (`ls.apple.com`, `guzzoni.apple.com`, `gs-loc.apple.com`, `apple-relay.*`, `mask-api.icloud.com`, `updates.cdn-apple.com`), `chatgpt.com/cdn-cgi/trace`, and `my.ippure.com` (falls back to `ipinfo.io` if unreachable) to compute egress purity.
- Full public IP addresses are compared strictly in memory, immediately masked to `a.b.*.*`, and discarded. Neither the UI, exported diagnostic reports, nor AI handoff prompts ever contain full IPs, raw latitude/longitude coordinates, passwords, or proxy subscription URLs (ASN/ISP/city are also stripped for `CN` or direct local broadband egress).
- Using **Let AI Fix It (`⇧⌘P`)** writes the redacted prompt locally to `~/Library/Caches/MacOverseas/ai-handoff-latest.md` with strict `0600` permissions (current user only). Only if you explicitly click a web AI target (ChatGPT / Claude / Grok / Perplexity) is the redacted prompt passed via URL query parameter.

</details>

---

## Build from Source

<details>
<summary>Click to expand: Local build, unit tests, Universal 2 packaging, and SHA-256 verification (macOS 13+)</summary>

Requires macOS 13+ and Xcode Command Line Tools. From the repository root:

```sh
bash build.sh                 # Runs all unit tests and builds a Universal 2 (arm64 + x86_64) .app
bash Tools/package.sh         # Builds Universal 2 DMG, ZIP, and SHA-256 checksums
```

After building, copy `dist/Mac外区伴侣.app` into `/Applications` to run the latest `main` build directly.

To verify a downloaded Release artifact:

```sh
shasum -a 256 MacOverseas-1.2.3-macOS-Universal.dmg
```

</details>

---

## Feedback and Community

Found a bug, false positive, or compatibility issue? **GitHub Issues** (ideal for attaching reproduction steps and redacted diagnostic reports) and **X (`@xiaoyuboi`)** are the fastest channels for global users. Chinese-speaking users can also reach the author via QQ Channel or WeChat:

<table>
  <tr>
    <td align="center" width="34%">
      <b>Global Channels (Recommended)</b><br /><br />
      <a href="https://github.com/yushu-ing/MacOverseas/issues"><img src="https://img.shields.io/badge/GitHub-Open%20an%20Issue-2563EB?style=for-the-badge&logo=github&logoColor=white" alt="Open a GitHub Issue" /></a><br /><br />
      <a href="https://x.com/xiaoyuboi"><img src="https://img.shields.io/badge/Follow-@xiaoyuboi-111827?style=for-the-badge&logo=x&logoColor=white" alt="X @xiaoyuboi" /></a><br /><br />
      <sub>Bug reports · Diagnostics · Release updates</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/qr-qq-channel.png" alt="QQ Channel QR: XiaoyuBoi001" width="148" /><br />
      <b>QQ Channel (CN)</b><br />
      <sub>ID: <code>XiaoyuBoi001</code></sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/qr-wechat.png" alt="WeChat Official Account QR" width="148" /><br />
      <b>WeChat Official Account (CN)</b><br />
      <sub>Tutorials & updates</sub>
    </td>
  </tr>
</table>

---

## Credits & License

- Location, `countryd`, and safe rollback engine: **[chuupiAye/macgps](https://github.com/chuupiAye/macgps)** (MIT License)
- Bundled China Mainland (`CH/A`) Apple Intelligence region unlock component (`RegionSpoof.kext`, `install.sh`): **[SkyBlue997/enableMacosAI](https://github.com/SkyBlue997/enableMacosAI)** (Apache License 2.0 — full license and modification notices are included in `Vendor/enableMacosAI/LICENSE`, `Vendor/enableMacosAI/NOTICE.txt`, and inside the App Bundle)

Original code in this repository is licensed under the [MIT License](LICENSE). The bundled third-party component `enableMacosAI` remains under its original [Apache-2.0 License](Vendor/enableMacosAI/LICENSE).
