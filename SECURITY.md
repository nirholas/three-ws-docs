# Security policy

## Reporting a vulnerability

Email **security@three.ws** (also published at <https://three.ws/.well-known/security.txt>). Please do not open a public issue for a vulnerability.

Include what you found, how to reproduce it, and the impact. We will acknowledge your report and keep you updated until it is resolved. If you want credit, say so and we will name you once it is fixed.

## What counts

- A flaw in the three.ws platform, desktop app, Android app or Seeker app
- A download, checksum or fingerprint published here that does not match what three.ws serves
- A link in these docs that points to a look-alike or malicious site

This repository contains documentation and small example snippets only. A mistake in a doc is a normal [issue](https://github.com/nirholas/three-ws-docs/issues); a risk to users is a security report.

## Never share secrets

Do not put a token, API key, seed phrase or private key in an issue, a pull request or an email. If you pasted one by accident, revoke it immediately.

## Stay safe

- The only official website is **three.ws**.
- Verify downloads against the published SHA-256 or certificate fingerprint: [desktop](docs/desktop/verify-download.md), [Android](docs/android/verify.md).
- three.ws staff will never ask for your seed phrase.

<!-- pq-crypto:start -->
## Cryptography and post-quantum readiness

Reviewed 2026-12-10 against NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA), NIST IR 8547 and NSA CNSA 2.0.

| Area | What this repository uses | Quantum status |
|---|---|---|
| Keys and signatures | A scan with three.ws `pq-scan` finds no key exchange, signature or wallet key code in this repository. | Nothing to migrate beyond the transport above. |

Dates that apply: NIST IR 8547 (final, October 2026) deprecates quantum-vulnerable signatures and key establishment (RSA, ECDSA, EdDSA, ECDH) after 2030 and disallows them after 2035, and disallows 112-bit symmetric ciphers in 2030. CNSA 2.0 requires quantum-resistant algorithms in new US National Security System acquisitions from 2027-01-01. AES-256 and SHA-256 or stronger keep their security margin against quantum search.

Report a weakness in this section the same way as any other vulnerability. To re-run the scan: `node scripts/pq-scan.mjs <path-to-this-repo>` from [nirholas/three.ws](https://github.com/nirholas/three.ws).
<!-- pq-crypto:end -->
