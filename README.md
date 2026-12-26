<div align="center">

<a href="https://echolith.web.app">
  <img src="./assets/hero.svg" width="100%" alt="FeriKO // ECHOLITH" />
</a>

<br/>

[![Open Web App](https://img.shields.io/badge/LAUNCH_WEB_APP-echolith.web.app-8B5CF6?style=for-the-badge&logo=googlechrome&logoColor=FFFFFF&labelColor=09090D)](https://echolith.web.app)
[![Latest Build](https://img.shields.io/github/v/release/FeriKO-tech/echolith-releases?style=for-the-badge&color=22D3EE&label=LATEST_BUILD&logo=github&logoColor=22D3EE&labelColor=09090D)](https://github.com/FeriKO-tech/echolith-releases/releases/latest)
[![Install Guide](https://img.shields.io/badge/INSTALL_GUIDE-ALL_PLATFORMS-10B981?style=for-the-badge&logo=pwa&logoColor=FFFFFF&labelColor=09090D)](https://echolith.web.app/install/)
[![Discord Community](https://img.shields.io/badge/DISCORD-JOIN_COMMUNITY-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF&labelColor=09090D)](https://discord.gg/kkmcPsbmcr)

<br/>

![Lighthouse Mobile](https://img.shields.io/badge/LIGHTHOUSE_MOBILE-97_PERF_%7C_100_A11Y_%7C_0_CLS-8B5CF6?style=flat-square&labelColor=09090D)
![Lighthouse Desktop](https://img.shields.io/badge/LIGHTHOUSE_DESKTOP-98_PERF_%7C_100_SEO-22D3EE?style=flat-square&labelColor=09090D)
![Guest Bundle](https://img.shields.io/badge/INITIAL_JS-407_KB_GZIP_%7C_0_KB_GUEST_AUTH-10B981?style=flat-square&labelColor=09090D)
![VPS Budget](https://img.shields.io/badge/BACKEND_CAP-1_GB_RAM_%7C_1%2F8_OCPU-F43F5E?style=flat-square&labelColor=09090D)

</div>

<br/>

<img src="./assets/divider.svg" width="100%" alt="" />

### `◈ FEATURED FLAGSHIP // ECHOLITH`

> **ECHOLITH** is a free, ad-free, local-first cross-platform music player and real-time **Audio Lab** built with a Neo-Noir aesthetic. It pairs a static Next.js 16 / React 19 client on Firebase Hosting with a single-node streaming, metadata, and voice-search backend engineered to run reliably inside a `$0` budget (`1 GB RAM` / `1/8 OCPU` VPS).

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4><code>01 // AUDIO ENGINE &amp; STREAMING</code></h4>
      <ul>
        <li>Dual-deck Web Audio engine with gapless playback, <code>0-8s</code> crossfade, Auto-DJ BPM beatmatch &amp; Auto-Gain</li>
        <li>10-band EQ, headphone Auto-EQ, live Slowed + Reverb, 8D spatial orbit, Vocal Cut &amp; WAV clip export</li>
        <li>Zero-<code>ffmpeg</code> RFC 8216 HLS v7 + in-place MP4 <code>moov</code>/<code>mehd</code> normalization for iOS AVFoundation</li>
        <li>Offline Vault (IndexedDB) + private local playback (<code>FLAC</code>, <code>MP3</code>, <code>WAV</code>, <code>OGG</code>, <code>M4A</code>)</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4><code>02 // DISCOVERY, VOICE &amp; VISUALS</code></h4>
      <ul>
        <li>Dual-graph recommendations (YouTube Music + SoundCloud Related), <strong>Sonic Radar</strong> 2D wave tuner &amp; Taste Migration</li>
        <li>4-tier <code>$0</code> Voice &amp; Audio Search: Web Speech, native Capacitor STT, lazy on-device Whisper (<code>WebGPU</code>/<code>WASM q8</code>) &amp; <code>shazamio</code></li>
        <li><strong>Theater Mode</strong> (Wave, Bars, Mesh &amp; 3D WebGL), synced music videos &amp; time-synced LRCLIB lyrics with instant translation</li>
        <li>Pure <code>#000000</code> mobile <strong>OLED Edge Mode</strong> (Aurora, Bars, Wave) + Android lockscreen overlay with anti-burn-in shift</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><code>03 // SOCIAL, SYNC &amp; THEME STUDIO</code></h4>
      <ul>
        <li>Real-time <strong>Live Jam</strong> rooms &amp; collaborative playlists with per-item ownership (Firestore v2 subcollections)</li>
        <li>Mutual friend codes (<code>MNL-XXXXXX</code>), cross-device remote control, timestamp Handoff &amp; auto-delta playlist sync</li>
        <li><strong>Theme Studio</strong> (9 presets, custom HEX, glass blur, Adaptive Cover Sync, shareable theme codes) &amp; PNG Share Cards</li>
        <li>Local-first guest mode (no account needed), transparent <code>/privacy/</code> policy &amp; self-service account deletion</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4><code>04 // DISCORD ECOSYSTEM</code></h4>
      <ul>
        <li>Windows <strong>Discord Rich Presence</strong> via custom IPC bridge</li>
        <li>Zero-dependency Node.js 22 Discord bot (<code>&lt; 60 MB</code> RAM) with resumable Gateway v10 reconnect backoff</li>
        <li>Interactive <code>/vibe</code>, <code>/preset</code>, <code>/card</code> &amp; <code>/status</code> commands + AutoMod sync</li>
        <li>Live Discord online presence synced directly to <code>/about/</code></li>
      </ul>
    </td>
  </tr>
</table>

<img src="./assets/divider.svg" width="100%" alt="" />

### `◈ ARCHITECTURE &amp; ENGINEERING`

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4><code>MODULARITY &amp; PERFORMANCE</code></h4>
      <ul>
        <li><strong>Acyclic core modules:</strong> decomposed <code>audio/</code>, <code>store/</code> (7 Zustand slices), <code>youtube/</code>, <code>soundcloud/</code>, <code>streaming/</code>, <code>playlists/</code> &amp; <code>discover/</code> behind a unified <code>MusicSource</code> interface + 3-state <code>CircuitBreaker</code>.</li>
        <li><strong>Static SSR shell &amp; lazy boundaries:</strong> <code>0.9s</code> Mobile LCP, <code>0</code> CLS, <code>407 KB</code> gzip initial JS, <code>0 KB</code> Firebase SDK for guests, CSS-first chrome (zero eager Framer Motion) &amp; adaptive cover downscaling.</li>
        <li><strong>Enforced code hygiene:</strong> strict TypeScript, <code>0</code> ESLint errors/warnings, <code>0</code> explicit <code>any</code>, and ESLint layer boundary rules (<code>max-lines: 800</code>).</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4><code>SECURITY, PERSISTENCE &amp; CI/CD</code></h4>
      <ul>
        <li><strong>SQLite WAL + encrypted backups:</strong> built-in <code>node:sqlite</code> WAL (<code>550 MB</code> container cap), AES-256-GCM encrypted <code>VACUUM INTO</code> Telegram snapshots with <code>PRAGMA integrity_check</code>, and RS256-verified <code>/api/account/delete</code>.</li>
        <li><strong>Hardened web &amp; Firestore:</strong> strict Firestore rules v2 (no profile enumeration, Emulator-tested), synchronized <code>CSP-Report-Only</code> + <code>COOP</code> headers, NDJSON redacting logs &amp; ring-buffer <code>/api/metrics</code>.</li>
        <li><strong>Blocking delivery gates:</strong> SHA-pinned GitHub Actions running <code>quality</code>, Firestore Emulator rules, bundle budget &amp; <code>24</code> Chromium + WebKit Playwright E2E tests before VPS Docker &amp; ordered Firebase <code>rules -&gt; hosting</code> rollouts, backed by 5 ADRs &amp; a 5-incident runbook.</li>
      </ul>
    </td>
  </tr>
</table>

> **Honest operational trade-offs:** single-node `1 GB RAM` / `1/8 OCPU` VPS ceiling (`MAX_CONCURRENT_YTDLP = 1`, no multi-region failover) and reliance on upstream third-party media providers.

<img src="./assets/divider.svg" width="100%" alt="" />

### `◈ PLATFORMS &amp; RELEASES`

| Platform | Target | Highlights |
| :--- | :--- | :--- |
| ![Web](https://img.shields.io/badge/WEB_%26_PWA-09090D?style=flat-square&logo=googlechrome&logoColor=8B5CF6) | **[echolith.web.app](https://echolith.web.app)** | Instant launch (`0.9s` LCP), offline app-shell caching, iOS background direct playback |
| ![Windows](https://img.shields.io/badge/WINDOWS-09090D?style=flat-square&logo=windows&logoColor=22D3EE) | **Electron (`.exe`)** | Frameless Neo-Noir shell, floating mini-player, system tray, global hotkeys, Discord RPC, 1-click updater |
| ![Android](https://img.shields.io/badge/ANDROID-09090D?style=flat-square&logo=android&logoColor=10B981) | **Capacitor (`.apk`)** | Lazy Foreground Audio Service (`stopWithTask`), native on-device STT, lockscreen OLED Edge Mode, Offline Vault |
| ![iOS](https://img.shields.io/badge/iOS-09090D?style=flat-square&logo=apple&logoColor=FFFFFF) | **PWA / Unsigned `.ipa`** | Full-screen Safari PWA or native `.ipa` for AltStore / SideStore / TrollStore + native HLS v7 audio |

<div align="center">
  <br/>
  <a href="https://github.com/FeriKO-tech/echolith-releases/releases/latest">
    <img src="https://img.shields.io/badge/DOWNLOAD_OFFICIAL_BUILDS-FeriKO--tech%2Fecholith--releases-22D3EE?style=for-the-badge&logo=github&logoColor=22D3EE&labelColor=09090D" alt="Download Official Builds" />
  </a>
</div>

<br/>

<img src="./assets/divider.svg" width="100%" alt="" />

### `◈ TECH STACK`

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-09090D?style=for-the-badge&logo=typescript&logoColor=3178C6)
![Next.js](https://img.shields.io/badge/Next.js_16-09090D?style=for-the-badge&logo=nextdotjs&logoColor=FFFFFF)
![React](https://img.shields.io/badge/React_19-09090D?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-09090D?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8)
![WebGL](https://img.shields.io/badge/WebGL_%2F_Three.js-09090D?style=for-the-badge&logo=webgl&logoColor=F43F5E)
![Electron](https://img.shields.io/badge/Electron-09090D?style=for-the-badge&logo=electron&logoColor=22D3EE)
![Capacitor](https://img.shields.io/badge/Capacitor-09090D?style=for-the-badge&logo=capacitor&logoColor=119EFF)
![Node.js](https://img.shields.io/badge/Node.js_22-09090D?style=for-the-badge&logo=nodedotjs&logoColor=10B981)
![SQLite](https://img.shields.io/badge/SQLite_WAL-09090D?style=for-the-badge&logo=sqlite&logoColor=38BDF8)
![Docker](https://img.shields.io/badge/Docker-09090D?style=for-the-badge&logo=docker&logoColor=2496ED)
![Firebase](https://img.shields.io/badge/Firebase-09090D?style=for-the-badge&logo=firebase&logoColor=F5C451)
![Playwright](https://img.shields.io/badge/Playwright_%2B_Vitest-09090D?style=for-the-badge&logo=playwright&logoColor=2EAD33)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-09090D?style=for-the-badge&logo=githubactions&logoColor=8B5CF6)

</div>

<br/>

<img src="./assets/divider.svg" width="100%" alt="" />

<div align="center">

`◈` **[Launch ECHOLITH](https://echolith.web.app)** `·` **[About & FAQ](https://echolith.web.app/about/)** `·` **[Install](https://echolith.web.app/install/)** `·` **[Privacy](https://echolith.web.app/privacy/)** `·` **[Releases](https://github.com/FeriKO-tech/echolith-releases)** `·` **[Discord](https://discord.gg/kkmcPsbmcr)** `◈`

</div>
