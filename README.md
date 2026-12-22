<div align="center">

<a href="https://echolith.web.app">
  <img src="./assets/hero.svg" width="100%" alt="FeriKO // ECHOLITH" />
</a>

<br/>

[![Open Web App](https://img.shields.io/badge/LAUNCH_WEB_APP-echolith.web.app-8B5CF6?style=for-the-badge&logo=googlechrome&logoColor=FFFFFF&labelColor=09090D)](https://echolith.web.app)
[![Latest Build](https://img.shields.io/github/v/release/FeriKO-tech/echolith-releases?style=for-the-badge&color=22D3EE&label=LATEST_BUILD&logo=github&logoColor=22D3EE&labelColor=09090D)](https://github.com/FeriKO-tech/echolith-releases/releases/latest)
[![Discord Community](https://img.shields.io/badge/DISCORD-JOIN_COMMUNITY-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF&labelColor=09090D)](https://discord.gg/kkmcPsbmcr)

</div>

<br/>

<img src="./assets/divider.svg" width="100%" alt="" />

### `◈ FEATURED FLAGSHIP // ECHOLITH`

> **ECHOLITH** is a free, ad-free cross-platform music player and real-time **Audio Lab** built with a Neo-Noir aesthetic. Designed for listeners who want studio-grade DSP, adaptive visuals, OLED lockscreen modes, and social listening without paywalls or subscriptions, engineered to survive on a $0 budget and a 1 GB RAM / 1/8 OCPU VPS.

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h4><code>01 // AUDIO ENGINE &amp; DSP</code></h4>
      <ul>
        <li>Dual-deck Web Audio engine with gapless playback &amp; crossfade (0-8s)</li>
        <li>10-band EQ, Auto-EQ, live Slowed + Reverb, 8D spatial &amp; bass boost</li>
        <li>One-click shareable <strong>DSP preset deep-links</strong> &amp; WAV export</li>
        <li>Offline Vault &amp; lossless local file playback (FLAC, MP3, WAV)</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4><code>02 // VISUALS &amp; OLED EDGE</code></h4>
      <ul>
        <li><strong>Theater Mode</strong> (Wave, Bars, Mesh &amp; 3D WebGL, target frame rates depend on display &amp; GPU)</li>
        <li>Synced music videos + live karaoke lyrics with instant translation</li>
        <li>Pure <code>#000000</code> mobile <strong>OLED Edge Mode</strong> (Aurora, Bars, Wave)</li>
        <li>Android lockscreen edge overlay &amp; anti-burn-in shift</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><code>03 // SOCIAL &amp; THEME STUDIO</code></h4>
      <ul>
        <li>Real-time <strong>Live Jam</strong> listening rooms &amp; collaborative playlists</li>
        <li>Mutual friend codes (<code>MNL-XXXXXX</code>) &amp; cross-device remote control</li>
        <li><strong>Theme Studio</strong> with adaptive cover sync &amp; live glass blur</li>
        <li>Shareable PNG quote cards &amp; playlist import</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4><code>04 // DISCORD ECOSYSTEM</code></h4>
      <ul>
        <li>Windows <strong>Discord Rich Presence</strong> (custom IPC bridge)</li>
        <li>Zero-dependency Node.js 22 Discord bot (<code>&lt; 60 MB</code> RAM)</li>
        <li>Interactive <code>/vibe</code>, <code>/preset</code>, <code>/card</code> &amp; <code>/status</code> commands</li>
        <li>Live Discord online presence synced directly to <code>/about</code></li>
      </ul>
    </td>
  </tr>
</table>

<img src="./assets/divider.svg" width="100%" alt="" />

### `◈ ENGINEERING &amp; OPS`

- **Modular cores:** acyclic decomposition of the audio engine, store slices, and stream resolver layers.
- **Persistence &amp; backups:** `SQLite WAL` with migrations, legacy JSON import, and `VACUUM INTO` backups.
- **Observability &amp; shutdown:** NDJSON logging with secret redaction, `X-Request-Id`, ring-buffer metrics, and graceful `SIGTERM` handling.
- **Quality gate:** Vitest with coverage, bundle budget checks, Playwright E2E against `out/`, plus ADRs and a 5-incident runbook.
- **Honest trade-offs:** single-node 1 GB RAM / 1/8 OCPU ceiling, reliance on upstream media sources, and ongoing hardening of Firestore rules (`jamRooms` / `collabPlaylists`) and large UI views.

<img src="./assets/divider.svg" width="100%" alt="" />

### `◈ PLATFORMS &amp; RELEASES`

| Platform | Build | Highlights |
| :--- | :--- | :--- |
| ![Web](https://img.shields.io/badge/WEB_%26_PWA-09090D?style=flat-square&logo=googlechrome&logoColor=8B5CF6) | **[echolith.web.app](https://echolith.web.app)** | Instant launch, offline app-shell caching, iOS background direct playback |
| ![Windows](https://img.shields.io/badge/WINDOWS-09090D?style=flat-square&logo=windows&logoColor=22D3EE) | **Electron (`.exe`)** | Smooth visuals, floating mini-player, system tray, global hotkeys, Discord RPC, 1-click updater |
| ![Android](https://img.shields.io/badge/ANDROID-09090D?style=flat-square&logo=android&logoColor=10B981) | **Capacitor (`.apk`)** | Foreground audio service, lockscreen OLED Edge Mode, Offline Vault, in-app APK updater |
| ![iOS](https://img.shields.io/badge/iOS-09090D?style=flat-square&logo=apple&logoColor=FFFFFF) | **PWA / Unsigned `.ipa`** | Full-screen Safari PWA or native `.ipa` for AltStore / SideStore / TrollStore |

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
![Next.js](https://img.shields.io/badge/Next.js-09090D?style=for-the-badge&logo=nextdotjs&logoColor=FFFFFF)
![React](https://img.shields.io/badge/React-09090D?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-09090D?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8)
![WebGL](https://img.shields.io/badge/WebGL-09090D?style=for-the-badge&logo=webgl&logoColor=F43F5E)
![Electron](https://img.shields.io/badge/Electron-09090D?style=for-the-badge&logo=electron&logoColor=22D3EE)
![Capacitor](https://img.shields.io/badge/Capacitor-09090D?style=for-the-badge&logo=capacitor&logoColor=119EFF)
![Node.js](https://img.shields.io/badge/Node.js-09090D?style=for-the-badge&logo=nodedotjs&logoColor=10B981)
![Docker](https://img.shields.io/badge/Docker-09090D?style=for-the-badge&logo=docker&logoColor=2496ED)
![Firebase](https://img.shields.io/badge/Firebase-09090D?style=for-the-badge&logo=firebase&logoColor=F5C451)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-09090D?style=for-the-badge&logo=githubactions&logoColor=8B5CF6)

</div>

<br/>

<img src="./assets/divider.svg" width="100%" alt="" />

<div align="center">

`◈` **[Launch ECHOLITH](https://echolith.web.app)** `·` **[Releases](https://github.com/FeriKO-tech/echolith-releases)** `·` **[Discord](https://discord.gg/kkmcPsbmcr)** `◈`

</div>
