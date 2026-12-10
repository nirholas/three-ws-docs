# Changelog

All notable changes to these docs. Dates are when the docs changed, not when the product shipped.

## Unreleased

### Fixed

- The 3D Studio no longer reads as account-free. Connecting and searching the catalog need no account, but making or rigging a model needs a free three.ws account, and `POST /api/3d/generate` answers `sign_in_required` without one (guides, prompts, snippets and the plugin skill corrected).
- Agent card guide now matches the live card: five skills, `required: false` on the x402 extension, the `securitySchemes`, the `A2A-Extensions` header and the card `url`.
- x402 catalog guide states the real document shape (97 services, 4558 `resources` entries) and the settlement chains.
- MCP directory guide lists the unified server and the other live entries, and the auth for the Studio and Grok servers.

### Added

- FAQ and a one-line definition in the README, `AGENTS.md`, and a catalog preview in `snippets/discovery/list-x402-services.mjs`.

## 2026-10-13

### Added

- Initial publication of the docs repository.
- Desktop app guides: install (Windows, Linux), verify a download, first run, the companion, the tray panel, local agents and approvals, troubleshooting. Documents release v0.1.0.
- Android guides: sideload the v1.0.0 APK, verify its certificate, using the app, how it works.
- Solana Seeker guides: dApp Store install, Seed Vault sign-in, Seeker verification, using the app.
- Agent discovery guides: well-known files, agent card, MCP directory, llms.txt, x402 catalog, skills.
- Prompt library generated from the live three.ws library (24 prompts).
- Five tutorials and copyable snippets for embeds, MCP clients, discovery fetches and checksum verification.
- Screenshots of the live download pages, web desktop, the Field, companion setup and the Seeker home screen.
