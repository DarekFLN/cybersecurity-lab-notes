# IDOR Access Control Bypass via URL Parameter

- **Lab Context:** TryHackMe — *Neighbour*
- **Category:** Web Exploitation & Broken Access Control
- **Target Service:** HTTP (`<TARGET_IP>:80`)

## Overview

Inspecting the HTML source code of a login page revealed credentials for a guest account (`guest:guest`). After logging in, the profile page used a visible `user=guest` parameter in the URL. Changing this parameter to `user=admin` exploited an Insecure Direct Object Reference (IDOR) vulnerability, allowing access to the administrator's profile and revealing the flag.

## Tools Used

- `Web Browser` — navigating the application and modifying URL parameters
- `Browser DevTools` — inspecting HTML source code (`Ctrl + U`) for exposed credentials

## Technical Walkthrough

### 1. Reconnaissance & Guest Credential Discovery

Opening `http://<TARGET_IP>/` displayed a login form for a cloud service called *Authentication Anywhere*, along with a note stating that visitors without an account could use a guest login.

Viewing the page's HTML source code (`Ctrl + U`) revealed a comment left by the developer showing that `guest` could be used as both the username and password.

### 2. Logging In & Identifying the IDOR

Entering `guest` as both username and password on the login form granted access to the user page, which displayed a welcome message:

```text
Hi, guest. Welcome to our site. Try not to peep at your neighbor's profile.
```

Checking the browser's address bar showed how the application identified the current profile:

```text
http://<TARGET_IP>/profile.php?user=guest
```

Seeing the username directly in the URL (`user=guest`) pointed to an **Insecure Direct Object Reference (IDOR)** vulnerability. An IDOR happens when an application uses an identifier from the user (like a URL parameter) to load a page or resource without checking if that user actually has permission to view it.

### 3. Exploiting the IDOR to Access the Admin Profile

To test whether the site was checking permissions properly, the `user` parameter in the address bar was manually changed from `guest` to `admin`:

```text
http://<TARGET_IP>/profile.php?user=admin
```

Pressing Enter loaded the administrator's profile page directly without asking for an admin password. The flag (`<REDACTED>`) appeared on the page, completing the challenge.

## Mitigation

- **Check user permissions on the server:** Always verify on the server side that the logged-in user is allowed to view the requested profile instead of trusting URL parameters.
- **Use server-side sessions instead of URL parameters:** Track who is logged in through a secure session rather than putting usernames like `user=guest` in the URL.
- **Remove credentials from HTML source code:** Delete default usernames, passwords, or developer comments from production HTML pages.
