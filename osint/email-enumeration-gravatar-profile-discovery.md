# Email Enumeration & Gravatar Profile Discovery

- **Lab Context:** TryHackMe — *Overheard at Breakfast*
- **Category:** OSINT & Account Enumeration
- **Target File:** Chat Screenshot

## Overview

Reading through a chat screenshot between two hotel guests revealed an email address (`lambobytelotushotel@gmail.com`) and a hint about a profile service starting with the letter "G". Checking the email with Holehe showed it was registered on Gravatar, where profiles are linked directly to an email hash. Opening the public Gravatar profile uncovered a Base64 string in the bio that decoded to the flag.

## Tools Used

- `Image Viewer` — reading the chat screenshot carefully
- `Holehe` — checking which websites an email address is registered on
- `Gravatar` — viewing the public profile tied to the email
- `base64` — decoding the hidden string from the bio

## Technical Walkthrough

### 1. Reading the Screenshot & Finding Clues

Downloading and reading the screenshot showed a chat between two guests staying at the Byte Lotus hotel (`Ponzi – Influencer` and `Lambo!`). Most of the conversation is casual talk, but when Ponzi asks about social media, Lambo gives two important clues:

1. **An email address:** `lambobytelotushotel@gmail.com`, which he mentions as his best way of communication.
2. **A hint about a service:** He mentions a free tool he used in the past to upload a profile and link his other social accounts, noting that its name starts with a `"G"`.

Because an email address can be searched across many websites, it gave a clear starting point, while the hint about the first letter made it easy to confirm the right platform later.

### 2. Checking Where the Email Is Registered (Holehe)

Next, the email address was entered into the web version of **Holehe**. Holehe is an OSINT tool that checks if an email is registered on different websites by looking at how those sites respond during sign-up or password-recovery flows, without needing a password or notifying the user.

The result showed that the email was registered on **Gravatar**. This matched both parts of the hint: the name starts with `"G"`, and Gravatar is a service where you upload a profile and link other accounts.

### 3. Checking the Gravatar Profile

Gravatar (*Globally Recognized Avatar*) ties a public profile and avatar to an email address. Because the profile page is built from a hash of the email, anyone who knows the email can still find the profile even if the owner has stopped using social media.

Opening Lambo's Gravatar profile showed the following message in the bio:

```text
Funny thing about email hashes, they follow you places you didn’t expect. Glad you found the right corner of the internet! Here is your prize:
VEhNe1MzY3JlVF9QcjBmaWwzX0g0c19iMzNuX0lkZW50MWZpM2R9
```

### 4. Identifying & Decoding the Base64 String

The string clearly isn't a normal word, so it was checked with an encoding identifier, which reported **Base64**. This can also be spotted by hand from a few clear details:

- **Characters used:** It only uses letters and numbers (`A-Z`, `a-z`, `0-9`), which belong to the Base64 alphabet.
- **Length:** It is `52` characters long, a multiple of `4`, which is common in Base64 strings.
- **Prefix:** It starts with `VEhN`, which is the Base64 encoding of `THM` (the standard prefix for TryHackMe flags).

To decode the string, it was passed to `base64 -d` in a Linux terminal:

```bash
echo 'VEhNe1MzY3JlVF9QcjBmaWwzX0g0c19iMzNuX0lkZW50MWZpM2R9' | base64 -d
```

This decoded the text and revealed the flag (`<REDACTED>`), completing the challenge.

## Mitigation

- **Use separate email addresses:** Use different or alias email addresses for public services so one exposed address cannot be used to trace all your accounts.
- **Delete old accounts properly:** Stopping use of social media does not remove linked profiles like Gravatar, which stay public through the email hash until closed.
- **Avoid giving hints in casual conversations:** Even without naming a platform directly, small clues like its first letter or features make it easy to narrow down an OSINT search.
