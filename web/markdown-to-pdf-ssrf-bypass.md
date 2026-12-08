# Markdown to PDF SSRF via HTML Injection

- **Lab Context:** TryHackMe — *MD2PDF*
- **Category:** Web Exploitation & Server-Side Request Forgery (SSRF)
- **Target Service:** HTTP (`<TARGET_IP>:80`)

## Overview

MD2PDF is a web app that turns Markdown text into a PDF file. Because the converter also renders HTML tags inside the input, adding an `<iframe>` tag makes the server load URLs while creating the PDF. Finding a hidden `/admin` page that only allowed connections from `localhost:5000` made it possible to load that internal page through SSRF and get the flag.

## Tools Used

- `Web Browser` — testing Markdown input and downloading the generated PDFs
- `ffuf` — searching for hidden directories and pages
- `curl` — checking HTTP status codes and response messages

## Technical Walkthrough

### 1. Testing HTML Injection & SSRF

Opening `http://<TARGET_IP>/` showed a simple page that converts Markdown text into a PDF document. Since many Markdown converters also render HTML tags, an `<iframe>` tag was tested in the input box:

```html
<iframe src="http://<TARGET_IP>" style="border:none; width:100%; height:300px;"></iframe>
```

The generated PDF showed the page inside the frame, confirming that the server itself loads the URL when building the PDF instead of the user's browser.

### 2. Checking Local File Access (`file://`)

Next, `file://` was tested to see if local files could be read directly from the server:

```html
<iframe src="file:///etc/passwd"></iframe>
```

The frame came back empty in the PDF, showing that the converter blocks `file://` links. Even though local files could not be read this way, sending HTTP requests to internal pages was still possible.

### 3. Finding Hidden Pages with `ffuf`

To look for hidden pages on the web server, `ffuf` was run against the target:

```bash
ffuf -u http://<TARGET_IP>/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

The scan found an `/admin` path returning a `403` status code:

```text
admin   [Status: 403, Size: 166, Words: 15, Lines: 5]
```

Checking the full response with `curl -v` showed why it was blocked:

```bash
curl -v http://<TARGET_IP>/admin
```

```html
HTTP/1.1 403 FORBIDDEN
<p>This page can only be seen internally (localhost:5000)</p>
```

This showed that `/admin` did not ask for a password. Instead, it only checked whether the request came from `localhost` on port `5000`.

### 4. Loading `/admin` via SSRF & Getting the Flag

Because the PDF converter runs on the same machine as the web server, any request it makes comes from `localhost`. Pointing the `<iframe>` straight to `http://localhost:5000/admin` bypassed that check:

```html
<iframe src="http://localhost:5000/admin" style="border:none; width:100%; height:300px;"></iframe>
```

Converting the input generated a PDF showing the `/admin` page and revealed the flag (`<REDACTED>`), completing the challenge.

## Mitigation

- **Block HTML tags in Markdown:** Disable or filter HTML tags like `<iframe>`, `<embed>`, and `<object>` before converting Markdown into a PDF.
- **Restrict internal requests from the converter:** Block the PDF generator from making requests to `localhost`, `127.0.0.1`, or internal ports like `5000`.
- **Use real login checks instead of IP restrictions:** Protect pages like `/admin` with proper login checks rather than trusting requests just because they come from `localhost`.
