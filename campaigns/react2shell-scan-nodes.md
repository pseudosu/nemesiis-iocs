# React2Shell scan-node kit (CVE-2025-55182)

An operation that exploits React Server Components servers, turns each hit into a "scan node", and mines the host for secrets. Seen against a honeypot on the dates in the main README. Everything below was captured from the attacker's own scripts; nothing was run.

## What it does

- The exploit is a multipart Flight request whose chunk resolves `$1:__proto__:then` (boundary string `bissa_cve_boundary`). It runs a recon script on the target and reads the result back through the error digest.
- A hit is recruited with `node_boot.sh`, which downloads the scanner, registers the host with the operator (`POST /intake/node`), harvests readable `.env` and credential files once, then loops: it asks the server for domains it has not handed out before (a "claims" table) and scans them with the same exploit.
- A one-shot script (`helena_dig.py`) reads AI-tool and developer credentials from the target: `~/.codex/auth.json`, `~/.claude/.credentials.json`, `.git-credentials`, `gh` hosts, `.netrc`, `.npmrc`, AWS keys, SSH keys and shell history, and posts each file to `/intake/file`, where a "vault" extractor mines it. It names specific victims by domain.
- The operator's panel presents as a "keysdash" sign-in page.

## Infrastructure

Command and payload host (a Cloudflare quick tunnel):

- `range-miscellaneous-wrapped-terminology.trycloudflare.com`

Operator token, as it appears in the scripts (`?k=`):

- `QmvpwitQ95mYKi3mEqNQ-oWU7RcQHyvi`

Endpoints: `/payload/<file>?k=<token>` (downloads), `/intake/node`, `/intake/hit`, `/intake/file`, `/claim`, `/report`. A newer variant talks to `http://<host>:8099`.

## Files

| File | SHA-256 |
|---|---|
| `(landing page)` | `40fc946a25117eb550f0e9ae9556015a4b1972969285c5bf6d5ac6a103219c1b` |
| `claim_scan.py` | `a7cec5c2ddefb4412bd32bfa6f59ca0c461d64e7da5dcbe4a210ed2a8ae311b4` |
| `db_probe.js` | `f4491df57800d3a94269aafe7414c853e5eea1aa542d6884212a2993246924ff` |
| `db_stage.sh` | `24772fd4b5c4136d859171e01a2cae7d289c557a3e40073af5f7ab7126ac3937` |
| `fanzeal_dig.py` | `69a81f8a72791e78635ba59259dda64328bb5b610233538f297062c91f052901` |
| `fast_recon.js` | `84a4a73fb36c2753451ea4c90afb17f62205733076418e495a1c03f0a5ee909c` |
| `helena_dig.py` | `a05b355ece5390d45d4711bedd520aa500862369acc77018cd0a8a334cbe71dd` |
| `node_boot.sh` | `a64b335b1a30f64c65bf9bce46f7bbf4977f944083c3271c472451de6b624ff1` |
| `node_claim.js` | `3ff0a9f1d60b43904d63cb68801248b0799e6b945e3816ac92bfb1a5d23dd8c3` |
| `node_scan.py` | `f59fa184fb97918f237784833ce17e6951a98eaf224241d00d7e88b8b1a11b65` |

Working directory on a node: `/tmp/.knode`; marker files `/tmp/.hd_once` and `/tmp/.fz_once`.

## Addresses that sent the exploit to the honeypot

- `34.61.29.137`
- `43.173.30.97`
- `76.13.155.56`

These are likely compromised hosts acting as scan nodes, not the operator.
