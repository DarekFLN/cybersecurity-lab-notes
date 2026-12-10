# Cybersecurity Lab Notes

Notes and step-by-step walkthroughs from cybersecurity labs and CTF challenges across TryHackMe, Hack The Box Academy, and local environments.

Each writeup covers the tools used, why the underlying vulnerability or behavior works the way it does, and practical mitigations to fix it. Flags and target IPs are replaced with `<REDACTED>` and `<TARGET_IP>` to avoid direct spoilers.

## Index

### Web
- [Exposed .git Repository Reconstruction & Inspection](web/exposed-git-repository.md)
- [Command Injection & Blacklist Bypass via Web Panel](web/command-injection-blacklist-bypass.md)
- [PHP 8.1.0-dev Backdoor Remote Code Execution](web/php-8.1.0-dev-backdoor-rce.md)
- [IDOR Access Control Bypass via URL Parameter](web/idor-access-control-bypass.md)
- [Client-Side Authentication Bypass via JavaScript Source Inspection](web/client-side-authentication-bypass.md)
- [Markdown-to-PDF SSRF via HTML Injection](web/markdown-to-pdf-ssrf-bypass.md)
- [Local File Inclusion (LFI) via Directory Traversal](web/local-file-inclusion-directory-traversal.md)
- [Information Disclosure via robots.txt & Directory Brute-Forcing](web/information-disclosure-directory-bruteforcing.md)

### Reverse Engineering
- [Static Binary Analysis & scanf Logic Bypass](reverse-engineering/static-analysis-scanf-password-bypass.md)

### OSINT
- [Email Enumeration & Gravatar Profile Discovery](osint/email-enumeration-gravatar-profile-discovery.md)
