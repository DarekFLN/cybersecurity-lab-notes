# Local File Inclusion (LFI) via Directory Traversal

- **Lab Context:** TryHackMe — *Lo-Fi*
- **Category:** Web Exploitation & Local File Inclusion (LFI)
- **Target Service:** HTTP (`<TARGET_IP>:80`)

## Overview

The web app used a `page=` parameter in the URL to load different pages without checking which files could be opened. Testing `../` sequences in `page=` allowed reading `/etc/passwd`, confirming a Local File Inclusion (LFI) vulnerability. Using the same path made it possible to read `flag.txt` from the main `/` folder and get the flag.

## Tools Used

- `Web Browser` — testing URL parameters and viewing page responses
- `curl` — sending direct HTTP requests and checking status codes

## Technical Walkthrough

### 1. Identifying the Vulnerable Parameter

Opening `http://<TARGET_IP>/` showed that the site loads pages using a `page=` parameter in the URL:

```text
http://<TARGET_IP>/?page=relax.php
```

When a web app takes a file name straight from the URL and opens it on the server, it can be vulnerable to **Local File Inclusion (LFI)** if it does not restrict which folders can be accessed. Requesting files directly in the URL without `page=` (like `http://<TARGET_IP>/etc/passwd`) returned `404 Not Found` errors, showing that the server only loads files through `page=`.

### 2. Validating LFI with /etc/passwd

Before looking for the flag, `/etc/passwd` was requested as a safe test to check if the server could read local files. Adding `../` moves up out of the website folder until reaching the main `/` folder of the system:

```text
http://<TARGET_IP>/?page=../../../../etc/passwd
```

The server returned an `HTTP 200` response showing the contents of `/etc/passwd`. This confirmed that `page=` was vulnerable to directory traversal and could read files outside the website folder.

### 3. Reading flag.txt & Getting the Flag

Once file access worked, the same `../` path in `page=` was used to test common flag file names (`user.txt`, `root.txt`, and `flag.txt`):

```text
http://<TARGET_IP>/?page=../../../../flag.txt
```

The request for `flag.txt` returned an `HTTP 200` response with the file contents, revealing the flag (`<REDACTED>`) and completing the challenge.

## Mitigation

- **Use a list of allowed pages:** Only allow `page=` to load a fixed list of expected pages (like `relax.php`) instead of taking any file path from the URL.
- **Block `../` in user input:** Remove or block `../` sequences before loading any file.
- **Limit file system permissions:** Run the web server with restricted permissions so it cannot read system files or folders outside the website folder.
