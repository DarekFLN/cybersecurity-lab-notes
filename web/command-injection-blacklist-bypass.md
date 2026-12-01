# Command Injection & Blacklist Bypass via Web Panel

- **Lab Context:** TryHackMe — *Pickle Rick*
- **Category:** Web Exploitation & Linux Privilege Escalation
- **Target Service:** HTTP (`<TARGET_IP>:80`)

## Overview

Checking the HTML source code and `robots.txt` of a target web application revealed a valid username and password. Logging into `/login.php` opened a web command panel that executed system commands directly on the host. Although common commands like `cat` and `nano` were blocked by a filter, using `less` and `sudo` allowed browsing the filesystem and reading restricted files in `/root`.

## Tools Used

- `Browser DevTools` — inspection of HTML source code for exposed comments
- `gobuster` — HTTP directory and file enumeration
- `pwd` — working directory verification
- `ls` — directory listing and filesystem browsing
- `less` — file inspection to bypass blocked reading commands
- `sudo` — privileged access to restricted files in `/root`

## Technical Walkthrough

### 1. Web Enumeration & Credential Discovery

Opening `http://<TARGET_IP>/` displayed a landing page stating that access to the underlying computer was needed to retrieve three secret ingredients.

Viewing the HTML source code (`Ctrl + U`) revealed a comment left by the developer with a username:

```html
<!--
  Note to self, remember username!
  Username: R1ckRul3s
-->
```

Next, `gobuster` was used to search for hidden files and directories on the web server:

```bash
gobuster dir -u http://<TARGET_IP>/ -w /usr/share/wordlists/dirb/common.txt -x php,txt,html
```

The scan found `/login.php` and `/robots.txt`. Opening `http://<TARGET_IP>/robots.txt` showed a single string instead of normal crawler rules:

```text
Wubbalubbadubdub
```

### 2. Authentication & Command Panel Access

Using the username from the HTML source (`R1ckRul3s`) and the string from `robots.txt` (`Wubbalubbadubdub`) on `http://<TARGET_IP>/login.php` granted access to `/portal.php`.

This page contained a command panel with an input box that passes commands directly to the Linux shell and displays the output on screen.

### 3. Command Filter Bypass (`cat` & `nano` Blocked)

Running `pwd` and `ls -la` inside the panel confirmed the working directory was `/var/www/html` and showed two interesting files alongside the PHP pages:

```text
Sup3rS3cretPickl3Ingred.txt
clue.txt
```

Trying to read `Sup3rS3cretPickl3Ingred.txt` with `cat` or `nano` was blocked by the panel, showing that common file-reading and editing commands were filtered out. To bypass this restriction, `less` was tested instead and worked:

```bash
less Sup3rS3cretPickl3Ingred.txt
```

This displayed the first ingredient (`<REDACTED>`). Reading `clue.txt` the same way (`less clue.txt`) revealed a hint pointing to the rest of the filesystem for the remaining ingredients.

### 4. Filesystem Exploration & Privilege Escalation

Remembering from the home page that the target machine belonged to Rick, `/home` was checked next:

```bash
ls /home
```

This listed two user folders: `rick` and `ubuntu`. Inside `/home/rick`, there was a file with no extension and a space in its name (`second ingredients`). Quoting the full path allowed `less` to read it:

```bash
less "/home/rick/second ingredients"
```

This revealed the second ingredient (`<REDACTED>`). Continuing through the system directories led to `/root`, which contained `3rd.txt`. Since the web user (`www-data`) lacked direct read permissions on `/root`, and had passwordless `sudo` privileges, the file was read using `sudo` with `less`:

```bash
sudo less /root/3rd.txt
```

This printed the third and final ingredient (`<REDACTED>`), completing the challenge.

## Mitigation

- **Remove credentials and hints from public files:** Delete developer comments containing usernames from production HTML, and do not store passwords or clues inside `robots.txt`.
- **Avoid direct shell execution and blacklists:** Do not pass user input from a web form straight into a system shell. Relying on command blacklists is weak because alternative binaries (`less`, `more`, `head`, `tail`) can still read files.
- **Restrict `sudo` permissions:** Remove passwordless `sudo` access for the `www-data` service account in `/etc/sudoers` so a compromised web panel cannot read or modify files in `/root`.
