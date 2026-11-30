# Exposed `.git` Repository Reconstruction & Inspection

- **Lab Context:** TryHackMe — *Room 404*
- **Category:** Web Enumeration & Information Disclosure
- **Target Service:** HTTP (`<TARGET_IP>:8080`)

## Overview

During enumeration of a web service on port `8080`, directory brute-forcing revealed an accessible `/.git/` path. Because directory listing was disabled on the web server, standard recursive download tools could not mirror the folder. Rebuilding the internal Git directory structure locally made it possible to inspect the commit history and recover tracked project files—such as `README.md`—that were never linked or visible through the web interface.

## Tools Used

- `nmap` — port and service discovery
- `gobuster` — HTTP directory enumeration
- `wget` — manual HTTP request testing
- `GitTools` (`gitdumper.sh`) — reconstruction of exposed `.git` repositories without directory indexing
- `git` — local inspection of commit logs, objects, and file contents

## Technical Walkthrough

### 1. Service Discovery & Web Enumeration

An initial `nmap` scan identified an HTTP service running on port `8080`. Directory enumeration with `gobuster` uncovered an exposed `/.git/` endpoint (`http://<TARGET_IP>:8080/.git/`).

When a `.git` directory is left accessible on a web server, it can expose the project's full commit history, internal documentation, and configuration or source files—including sensitive notes or credentials that may have been removed in later versions.

### 2. Why Direct Downloads Failed

Attempting to browse `/.git/` or download its contents directly does not produce a usable Git repository:

- **Broken directory structure:** Git relies on a specific internal folder hierarchy (`objects/`, `refs/`, `logs/`, `HEAD`, `config`). Downloading files flat into one folder causes duplicate filenames across subdirectories to be renamed (e.g., `HEAD`, `HEAD(1)`, `config(1)`), preventing `git` from recognizing the repository.
- **No directory listing for recursive `wget`:** A direct `wget` request to `/.git/` only returned a generic 437-byte `index.html` page. Because directory indexing was disabled on the server, recursive `wget` had no HTML links to follow.

### 3. Reconstructing the Repository with `GitDumper`

Without a visible file listing, recovery requires requesting standard, predictable Git paths blindly (`HEAD`, `config`, `index`, `refs/heads/main`, `logs/HEAD`, and referenced object hashes). `gitdumper.sh` from `GitTools` automates this process:

```bash
git clone https://github.com/internetwache/GitTools.git
cd GitTools/Dumper
./gitdumper.sh http://<TARGET_IP>:8080/.git/ ./dump
```

This rebuilt a valid `.git` folder inside `./dump/.git`. Receiving `404` responses for optional files (such as `packed-refs` or `refs/stash`) is normal, since the script checks a standard list of paths that not every repository uses.

### 4. Commit History & File Inspection

With a proper `.git` structure in place, standard Git commands worked locally:

```bash
cd ./dump
git log --all --oneline
```

```text
0f13550 (HEAD -> main) initial commit
```

To inspect the contents of that commit:

```bash
git show 0f13550
```

Because `0f13550` was the repository's initial commit, there was no earlier commit to compare against. Instead of showing a partial diff, `git show` printed the full contents of every tracked file as newly added, revealing sensitive notes left inside the project's `README.md`. Additional downloaded objects not reachable from `main` can also be checked using `git fsck --full` and `git cat-file -p <hash>`.

### 5. Why `README.md` Was Not Visible in the Browser

Even though `README.md` lived in the project directory, it never appeared when browsing the web application or checking *View Page Source*:

1. **Separate from the rendered HTML:** When a user visits the site, the server only sends the web page itself (such as `index.html`). Internal project files like `README.md` are documentation rather than part of the HTML markup, so the browser never loads or displays them.
2. **Unlinked files on the server:** Without directory listing enabled or a direct link pointing to `/README.md`, a normal visitor has no way to discover standalone files sitting alongside the web pages.
3. **Tracked in Git:** Because `README.md` was committed to the repository, reconstructing `.git` exposed the full file tree and its contents directly.

## Mitigation

- **Keep `.git` out of production web roots:** Deploy only the application files needed to run the site (for example, excluding `.git` during transfers with `rsync --exclude='.git'`) instead of serving a cloned repository directly.
- **Block access to hidden files on the web server:** Configure the web server (Apache or Nginx) to deny HTTP requests to `.git` and other dotfiles.
- **Rotate exposed secrets:** If a `.git` folder has been publicly accessible, treat any credentials, tokens, or sensitive notes in its commit history as compromised and replace them.
