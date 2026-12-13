# NemesIIS indicators

Indicators for **NemesIIS (CVE-2026-142748)**, the IIS / ASP.NET remote code execution flaw, collected from a
low-interaction honeypot that imitates an unpatched IIS server. Nothing sent to the honeypot is ever executed.
Updated automatically. Last update: **2026-12-13**.

| File | What it holds |
|---|---|
| `ips.txt` | 12 addresses seen sending the exploit (one per line) |
| `ips.csv` | the same, with first/last seen, request counts, user agents and source; also 0 addresses reported publicly by others (the source is named) |
| `hashes.txt`, `hashes.csv` | 4 files the exploit delivered: SHA-256, file name, type, download URL, VirusTotal and sandbox links |
| `urls.txt` | download URLs used by the droppers (query strings removed) |
| `user_agents.txt` | exploit tool user agents |
| `markers.txt` | request and response strings the exploit uses, and the WinSxS builds it sweeps |
| `iocs.json` | everything above in one file |

## Read this before blocking

- Many source addresses are **other people's compromised servers**, not the attacker's own. Expect them to change
  hands. Use them for detection and short-lived blocks, not as permanent evidence against an owner.
- A row with kind `assessment` is a tool that declared an authorised assessment in its User-Agent.
- Download URLs point at attacker infrastructure or abused cloud storage. Do not open them on a machine you care about.
- Hashes are of malware. Handle files in an isolated environment.

Observed by an unpatched-IIS honeypot. Provided as is. Released under CC0 1.0: use freely.
