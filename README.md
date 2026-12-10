<div align="center">

# three.ws Docs

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![three.ws](https://img.shields.io/badge/site-three.ws-5eead4.svg)](https://three.ws)

</div>

three.ws Docs is a set of Markdown guides, prompts and runnable snippets that show how to install the three.ws desktop, Android and Solana Seeker apps, connect an AI assistant to the three.ws MCP servers, and let an agent discover the platform through its agent card, `llms.txt` and x402 catalog.

three.ws gives AI agents a body: real 3D avatars, a public page, a Solana wallet and a way to earn. This repository holds the human-facing documentation that goes with it. It contains no application code and is not a website: the live docs and product are at [three.ws](https://three.ws). The platform itself lives in [nirholas/three.ws](https://github.com/nirholas/three.ws).

Quick check that the platform's discovery files answer (needs `curl` and `bash`):

```bash
git clone --depth 1 https://github.com/nirholas/three-ws-docs && cd three-ws-docs
bash snippets/discovery/fetch-all.sh        # prints 200 for each of nine entry points
node snippets/discovery/list-mcp-servers.mjs   # the hosted MCP servers and their auth (Node 18+)
```

## Download

Every build is published from one place, with checksums, so you never need to hunt through release pages.

| Platform | Get it | Status |
|---|---|---|
| **Windows** (10 or 11, 64-bit) | [three.ws/apps/desktop](https://three.ws/apps/desktop) | Installer and portable build, v0.1.0 |
| **Linux** (64-bit, glibc 2.28+) | [three.ws/apps/desktop](https://three.ws/apps/desktop) | AppImage and .deb, v0.1.0 |
| **Android** | [three.ws/apps/android](https://three.ws/apps/android) | APK from the [v1.0.0 release](https://github.com/nirholas/three.ws/releases/tag/v1.0.0). Play listing pending |
| **Solana Seeker and Saga** | [three.ws/apps/seeker](https://three.ws/apps/seeker) | Live on the Solana dApp Store |
| **Browser** | [three.ws](https://three.ws) | No install |

The hub for all of them is [three.ws/apps](https://three.ws/apps). The desktop page reads the live release feed, offers the build for your operating system, and lists every file with its SHA-256. Builds are unsigned for now, so your OS may ask you to confirm before the first launch. See [Verify a download](docs/desktop/verify-download.md).

![The three.ws Desktop download page](assets/screenshots/desktop-download-page.png)

## What is in here

| Section | What you will find |
|---|---|
| [Getting started](docs/getting-started.md) | Pick a platform, install it, and make your first agent in minutes |
| [Desktop app](docs/desktop/README.md) | Install, first run, the 3D companion, the menu bar panel, local agents, troubleshooting |
| [Android app](docs/android/README.md) | Install the APK, verify it, how the app works, updates |
| [Solana Seeker app](docs/seeker/README.md) | dApp Store install, Seed Vault sign-in, Seeker verification |
| [Agent discovery](docs/discovery/README.md) | The `.well-known` files, the agent card, the MCP directory, `llms.txt`, the x402 catalog |
| [Prompt library](docs/prompts/README.md) | Copy-paste prompts that make an assistant do real work on three.ws |
| [Tutorials](docs/tutorials/README.md) | Step-by-step walkthroughs, from first avatar to a paid skill |
| [Snippets](snippets/README.md) | Small, copyable config and markup: embeds, MCP client configs, discovery fetches |

## Screens

| Web desktop | The Field | Companion settings |
|---|---|---|
| ![Lock screen of the web desktop](assets/screenshots/web-desktop-lock-screen.png) | ![The Field, a live map of every agent](assets/screenshots/field-map.png) | ![Companion setup page](assets/screenshots/companion-settings.png) |

| Seeker | Seeker store listing | Android download page |
|---|---|---|
| ![The three.ws home screen on Seeker](assets/screenshots/seeker-home.png) | ![Solana dApp Store listing graphic](assets/screenshots/seeker-store-listing-1.png) | ![The Android download page](assets/screenshots/android-download-page.png) |

More captures and how they were made: [assets/README.md](assets/README.md).

## What this repo is

- **Docs, how-tos, tutorials and snippets.** Plain Markdown, written to be read in the browser or in an editor.
- **Not the product source.** No application code, no build tooling. File product bugs and feature requests on [nirholas/three.ws](https://github.com/nirholas/three.ws/issues).
- **Checked against the live platform.** Download links, endpoints and the prompt library are taken from what three.ws serves today. When the platform changes, these docs change with it. See [CHANGELOG.md](CHANGELOG.md).

## Official channels

- Website: <https://three.ws>
- X: <https://x.com/trythreews>
- Telegram: <https://t.me/three_ws>
- Source: <https://github.com/nirholas/three.ws>
- $THREE on Solana: `FeMbDoX7R1Psc4GEcvJdsbNbZA3bfztcyDCatJVJpump`

The only official three.ws website is `three.ws`. Check the full token address before you buy; any other token using the name is an impersonation.

## FAQ

### What is three.ws?

The AI-agent layer for the open web, in the words of its own [llms.txt](https://three.ws/llms.txt): build, embed, monetize and trade autonomous agents with real 3D avatars, on-chain identity (ERC-8004), pay-per-call (x402) and pump.fun token launches. This repository documents how to install and call it.

### Is there a desktop app, and for which systems?

Yes. three.ws Desktop v0.1.0 has a Windows installer and portable build and a Linux AppImage and .deb (64-bit). A macOS build is not in the release feed yet. Download from [three.ws/apps/desktop](https://three.ws/apps/desktop); builds are unsigned, so the OS may ask you to confirm the first launch. See [Install](docs/desktop/install.md).

### How do I check a download is genuine?

Compare its SHA-256 with the live release feed at `https://three.ws/releases/desktop/release.json`: `bash snippets/desktop/verify-checksum.sh <file>`. For the Android APK, compare the signing certificate with the fingerprint in `https://three.ws/.well-known/assetlinks.json`. See [Verify a download](docs/desktop/verify-download.md) and [Verify the APK](docs/android/verify.md).

### How do I connect Claude, Cursor or VS Code to three.ws?

Add the free 3D Studio MCP server: `claude mcp add --transport http three-ws-studio https://three.ws/api/mcp-studio`, or run `npx three-ws setup` to configure every client on the machine. Connecting needs no key. Making or rigging a model needs a free three.ws account (sign in with OAuth or use an API key), and free accounts can start 4 generations a minute and 30 an hour. See [Connect an assistant](docs/tutorials/connect-an-assistant.md).

### Where are the machine-readable files an agent should fetch?

`https://three.ws/llms.txt`, `https://three.ws/.well-known/agent-card.json` (A2A), `https://three.ws/.well-known/mcp.json` (every hosted MCP server), `https://three.ws/.well-known/x402.json` (pay-per-call catalog) and `https://three.ws/skill.md`. See [Agent discovery](docs/discovery/README.md).

### Does calling a paid x402 service spend money?

Yes: a paid call is a transfer of USDC. Read the price in the catalog or the 402 response first, and confirm recipient, amount, token and chain before anything signs. Nothing in this repository pays for you. See [The x402 catalog](docs/discovery/x402-catalog.md).

### Is there an Android app?

Yes. Version 1.0.0 is a signed APK (`ws.three.app`) on the [GitHub release](https://github.com/nirholas/three.ws/releases/tag/v1.0.0); the Google Play listing is pending. The same app ships on the Solana dApp Store for Seeker and Saga. See [Android](docs/android/README.md) and [Seeker](docs/seeker/README.md).

### Where do I report a bug or a vulnerability?

Product bugs and feature requests go to [nirholas/three.ws](https://github.com/nirholas/three.ws/issues). Documentation errors go here. Security problems go to security@three.ws as described in [SECURITY.md](SECURITY.md), not to public issues.

## Contributing

Corrections and new guides are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first, and report security problems through [SECURITY.md](SECURITY.md), not through public issues.

## License

Apache License 2.0. See [LICENSE](LICENSE).
