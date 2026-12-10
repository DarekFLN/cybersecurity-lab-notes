# Information Disclosure via robots.txt & Directory Brute-Forcing

- **Lab Context:** TryHackMe — *Hidden Deep Into my Heart*
- **Category:** Web Enumeration & Information Disclosure
- **Target Service:** HTTP (`<TARGET_IP>:5000`)

## Overview

Enumerating a Python/Flask web application exposed on port `5000` revealed a publicly accessible `robots.txt` file containing both a disallowed directory path and a plaintext password left inside a developer comment. Brute-forcing subdirectories within that hidden path uncovered an unlinked administrative login panel, where authenticating with the leaked credentials granted access to the dashboard and the flag.

## Tools Used

- `nmap` — port scanning, service detection, and default NSE script enumeration
- `dirb` — HTTP directory discovery on the web root
- `gobuster` — subdirectory brute-forcing inside the hidden vault path
- `Web Browser` — inspection of `robots.txt` and authentication to the admin panel

## Technical Walkthrough

### 1. Port Scanning & Web Root Enumeration

Opening `http://<TARGET_IP>:5000/` in a browser displayed a static themed landing page with no interactive functionality.

Running a full TCP port scan with service detection and default scripts alongside directory enumeration on the web root mapped the exposed service:

```bash
nmap -sVC <TARGET_IP> -p-
dirb http://<TARGET_IP>:5000/
```

The scan identified a Werkzeug (Python/Flask) development server listening on port `5000`. Both the `http-robots.txt` NSE script and `dirb` confirmed the presence of `/robots.txt` referencing a disallowed `/cupids_secret_vault/*` path.

### 2. Inspecting `robots.txt` for Leaked Paths & Credentials

Requesting `http://<TARGET_IP>:5000/robots.txt` exposed the restricted vault route together with a hardcoded plaintext password left inside a comment:

```text
User-agent: *
Disallow: /cupids_secret_vault/*

# cupid_arrow_2026!!!
```

Because `robots.txt` is publicly readable by anyone without authentication, listing sensitive paths or leaving developer notes inside it exposes them directly to visitors.

### 3. Directory Brute-Forcing Inside the Hidden Vault

Navigating to `http://<TARGET_IP>:5000/cupids_secret_vault/` displayed a message stating *"You found the secret vault, but there's more to discover,"* hinting at deeper hidden routes.

To discover unlinked endpoints beneath that directory, `gobuster` was run against the vault path with a standard wordlist:

```bash
gobuster dir -u http://<TARGET_IP>:5000/cupids_secret_vault/ -w /usr/share/seclists/Discovery/Web-Content/big.txt -t 20
```

The scan returned a single valid endpoint:

```text
/administrator (Status: 200)
```

### 4. Admin Panel Authentication & Flag Retrieval

Opening `http://<TARGET_IP>:5000/cupids_secret_vault/administrator` presented an administrative login form.

Testing common administrative usernames paired with the password leaked in `robots.txt` (`admin` / `cupid_arrow_2026!!!`) granted access to the admin dashboard and displayed the flag (`<REDACTED>`).

## Mitigation

- **Keep secrets and private paths out of `robots.txt`:** Remove passwords, tokens, and sensitive endpoints from `robots.txt`, restricting its contents strictly to public search engine indexing rules.
- **Avoid security through obscurity:** Do not rely on unlinked URLs like `/administrator` for protection; enforce proper authentication, role-based access control, and IP restrictions or MFA.
- **Implement brute-force protections:** Add rate limiting, account lockout thresholds, or CAPTCHA mechanisms to login forms, and avoid predictable usernames such as `admin`.
