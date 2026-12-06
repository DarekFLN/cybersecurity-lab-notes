# Client-Side Authentication Bypass via JavaScript Source Inspection

- **Lab Context:** TryHackMe — *CyberHeroes*
- **Category:** Web Exploitation & Client-Side Authentication
- **Target Service:** HTTP (`<TARGET_IP>:80`)

## Overview

Scanning the target machine with `nmap` showed SSH and an Apache web server running on port `80`. Browsing the site led to a login page (`/login.html`) that checked the login directly in client-side JavaScript. Reading the HTML source code exposed the `authenticate()` function with a hardcoded username and a reversed password, making it easy to log in and get the flag.

## Tools Used

- `nmap` — port scanning and service version detection
- `Web Browser` — browsing the site and submitting the login form
- `Browser DevTools` — inspecting the HTML and JavaScript source code (`Ctrl + U`)

## Technical Walkthrough

### 1. Port Scan & Web Enumeration

A full-port `nmap` scan with default scripts and version detection was run against the target:

```bash
nmap -sCV -p- <TARGET_IP>
```

Two ports were open:

```text
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu
80/tcp open  http    Apache httpd 2.4.48 ((Ubuntu))
|_http-title: CyberHeros : Index
```

Without credentials for SSH, the website on port `80` was the main target. Browsing `http://<TARGET_IP>/` like a normal user led directly to a login page at `http://<TARGET_IP>/login.html`, so no directory brute-forcing was needed.

### 2. Reading the JavaScript Source Code

Opening the page source (`Ctrl + U`) on `login.html` showed a JavaScript function called `authenticate()` at the bottom of the file that checks the login on the client side:

```javascript
if (a.value=="h3ck3rBoi" & b.value==RevereString("54321@terceSrepuS"))
```

Looking at that line gave both credentials directly:

- **Username (`a.value`):** Written in plaintext as `h3ck3rBoi`.
- **Password (`b.value`):** Checked against `RevereString("54321@terceSrepuS")`. Since `RevereString()` simply reverses the text (keeping the original spelling from the page's script), reading `"54321@terceSrepuS"` backwards gives `SuperSecret@12345`.

Because JavaScript runs inside the user's browser, anything the browser checks can also be read by the user.

### 3. Logging In & Getting the Flag

Entering `h3ck3rBoi` and `SuperSecret@12345` in the login form passed the `authenticate()` check. Once the credentials matched, the script requested a hidden text file (`RandomLo0o0o0o0o0o0o0o0o0o0gpath12345_Flag_<user>_<password>.txt`) and displayed the flag (`<REDACTED>`) on the page, completing the challenge.

## Mitigation

- **Validate logins on the server:** Never check usernames or passwords in client-side JavaScript; send login requests to the server and verify them there.
- **Remove hardcoded credentials from source code:** Keep usernames, passwords, and hidden file paths out of public HTML and JavaScript files.
- **Do not rely on string reversal for security:** Reversing a string only hides text at first glance and is not real protection against anyone reading the page source.
