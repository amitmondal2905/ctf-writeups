# CTF Writeup: Ohmly
**Platform:** WebverseLabs Pro  
**Difficulty:** Junior  
**Category:** Path Traversal (Directory Traversal)  
**Flag:** `WEBVERSE{7aa101c2d3449b24f7f77002be15beec}`

---

## Briefing Summary

Ohmly is a two-person electronics component business. They built their own site and wired up datasheet downloads quickly — "it's only PDFs in one folder" — passing the filename directly in a URL parameter with no sanitization. Nobody reviewed it since.

---

## Reconnaissance

Browsing the site revealed a datasheet download feature. Clicking a component's datasheet link produced this request:

```
GET /datasheet?doc=atmega328p.pdf
```

The `doc` parameter takes a filename directly. The server likely prepends the PDF folder path server-side — meaning user input controls part of the file path.

---

## Vulnerability Analysis

**Path Traversal (CWE-22)**

The `doc` parameter is passed directly to a file-read operation with no sanitization. By injecting `../` sequences, an attacker can climb out of the intended `/datasheets/` directory and read arbitrary files that the web server process (`www-data`) has permission to access.

No authentication is required — the download endpoint is public.

---

## Exploitation

### Step 1: Confirm path traversal

```
GET /datasheet?doc=../../../../../../etc/passwd
```

Response: full contents of `/etc/passwd`, confirming the vulnerability. Also revealed a real user `ohmly` with home directory at `/home/ohmly`.

### Step 2: Read the flag

Tried common CTF flag locations:

```
GET /datasheet?doc=../../../../../../flag.txt
```

Response:

```
WEBVERSE{7aa101c2d3449b24f7f77002be15beec}
```

Flag was stored at the filesystem root `/flag.txt`.

---

## Impact

An unauthenticated attacker can read any file on the server readable by the web process — including configuration files, credentials, SSH keys, source code, and sensitive application data. This is a full server file disclosure vulnerability.

---

## Remediation

1. **Never pass user input directly to file operations** — resolve the full path server-side from a safe base directory
2. **Validate against a whitelist** — only allow known, expected filenames (e.g. match against a list of actual PDF filenames)
3. **Use `realpath()` and check the prefix** — resolve the canonical path and verify it starts with the intended base directory before serving the file
4. **Run the web server with minimal permissions** — `www-data` should only have read access to the files it needs to serve

---

*Writeup by Amit | WebverseLabs Pro CTF Series*
