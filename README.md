# NemesIIS indicators

Indicators for **NemesIIS (CVE-2026-142748)**, the IIS / ASP.NET remote code execution flaw, collected from a
low-interaction honeypot that imitates an unpatched IIS server. Nothing sent to the honeypot is ever executed.
Updated automatically. Last update: **2026-12-31**.

| File | What it holds |
|---|---|
| `ips.txt` | 1141 addresses seen sending the exploit (one per line) |
| `ips.csv` | the same, with first/last seen, request counts, user agents and source; also 0 addresses reported publicly by others (the source is named) |
| `hashes.txt`, `hashes.csv` | 1527 files the exploit delivered: SHA-256, file name, type, download URL, VirusTotal and sandbox links |
| `urls.txt` | download URLs used by the droppers (query strings removed) |
| `network.txt`, `network.csv` | addresses found inside the delivered files (URLs, mining pools) or seen in a sandbox run (domains, IPs). Each row names the file it came from and whether it is a string in the file or a sandbox observation |
| `commands.txt`, `commands.csv` | command lines attackers ran through the exploit after it worked (what the honeypot saw; nothing was executed): category, how often, from how many addresses, and whether our reply was fixed (canned) or written by a model (llm). Random temp file ids, query strings and our own address are removed |
| `secrets_targeted.txt`, `secrets_targeted.csv` | files and folders attackers' commands look for to steal secrets (cloud keys, web.config, .env files, git and package tokens, unattended-install files, shell history), grouped by kind with how often they were asked for. Useful as a list of paths to watch for reads, or to place decoys on |
| `secrets_probed.csv` | web paths requested because they usually hold secrets (`.env`, `*.ini`, `*.config`, cloud credential files for AWS/Azure/Google, keys, tokens). Rebuilt from the logs on every update, so a new path appears as soon as it is seen |
| `c2.csv`, `c2.txt` | 29 command-and-control endpoints (host:port) that an analyst recovered from the code of a delivered file by static analysis (decompiling it; the file was never run and the address never contacted). `c2.csv` gives the address, port, the file's SHA-256 (empty when the file itself is withheld), a short analyst label, the day the file was first captured and the method. A label describes what the file does; it is not an attribution. Sandbox-read configurations are in `network.csv` instead |
| `user_agents.txt` | exploit tool user agents |
| `markers.txt` | request and response strings the exploit uses, and the WinSxS builds it sweeps |
| `iocs.json` | everything above in one file |

## Read this before blocking

- Many source addresses are **other people's compromised servers**, not the attacker's own. Expect them to change
  hands. Use them for detection and short-lived blocks, not as permanent evidence against an owner.
- A row with kind `assessment` is a tool that declared an authorised assessment in its User-Agent.
- Rows in `network.csv` marked "strings in the file" were found inside a program and can include addresses that
  are only compiled in; "sandbox run" rows are what a run actually contacted (kept only for runs scored 7+ or with an
  identified family); "extracted configuration" rows are C2 or pool addresses tria.ge read out of the malware's own
  config, the most reliable kind. Check before blocking.
- Download URLs point at attacker infrastructure or abused cloud storage. Do not open them on a machine you care about.
- Every file that a request held itself is listed (plain text is not). A file that was only downloaded, or that was packed in
  another one, and every download link needs proof first: VirusTotal, a sandbox or our own analysis calls the file
  malicious. This does not hold for the command lines and the strings in listed files: they can name a harmless address.
  Handle files in an isolated environment.

Observed by an unpatched-IIS honeypot. Provided as is. Released under CC0 1.0: use freely.
