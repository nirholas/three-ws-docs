# AGENTS.md

Instructions for AI coding agents working in this repository.

## What this is

Documentation for the three.ws desktop, Android and Solana Seeker apps and for three.ws agent discovery. Markdown guides live in `docs/`, copyable examples in `snippets/` (`embed/`, `mcp/`, `discovery/`, `desktop/`), screenshots in `assets/screenshots/`, and a Claude Code plugin in `plugins/three-ws-guide/` (marketplace file `.claude-plugin/marketplace.json`). There is no build step, no package manifest and no application code. It is not a website: the product and its docs are served from three.ws. Product source and issues live in `nirholas/three.ws`.

## Layout

- `docs/desktop/`, `docs/android/`, `docs/seeker/`: install, verify, use
- `docs/discovery/`: well-known files, agent card, MCP directory, llms.txt, x402 catalog, skills
- `docs/prompts/`: copies of the live prompt library at `https://three.ws/prompts.json` (24 prompts)
- `docs/tutorials/`: five walkthroughs
- `snippets/`: shell and Node scripts (Node 18+) that only perform read-only GET requests, plus MCP client configs and embed markup

## Rules

- Every URL, command, version, count and fingerprint must be checked against the live platform before it is written, and counts carry a date. Run the snippet or `curl` it.
- Never add secrets, tokens, private URLs or application source.
- Never pay, sign or send a transaction. Paid x402 endpoints are documented with price and recipient review only.
- Existing mentions of three.ws and `$THREE` stay as written. Do not add links to other tokens or projects.
- Screenshots follow `assets/README.md` (signed out or a throwaway account).
- Do not use the em-dash character.
- Keep `SECURITY.md` between the `pq-crypto` markers untouched.

## Check your change

```bash
bash snippets/discovery/fetch-all.sh          # every line should print 200
node snippets/discovery/list-mcp-servers.mjs
node snippets/discovery/list-x402-services.mjs
bash snippets/desktop/verify-checksum.sh <downloaded-file>
```
