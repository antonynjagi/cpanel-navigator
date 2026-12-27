---
name: cpanel-navigator
description: Automates cPanel (port 2083) and WHM (port 2087) web hosting tasks through a browser. Use when the user needs to upload or edit files on a live server, manage MySQL databases, change PHP versions, create email accounts, add cron jobs, edit DNS records, manage SSL, read logs, whitelist an IP in CSF, or do anything else inside a cPanel or WHM interface. Triggers on phrases like "deploy to cpanel", "upload via cpanel file manager", "create database in cpanel", "cpanel terminal", "navigate cpanel", "whm", or "push to production via cpanel".
license: MIT
compatibility: Needs a browser automation tool (the browser-use CLI, Playwright, or the agent's own browser) and network access to the cPanel server.
metadata:
  author: antonynjagi
  version: "1.1"
---

# cPanel Navigator

Do cPanel (port 2083) and WHM (port 2087) tasks in a browser: sign in, File Manager uploads and edits, MySQL databases, PHP version, email, cron, DNS, SSL, logs and the CSF firewall.

Read `references/cpanel-reference.md` for the full section URL map, theme differences and known quirks.

## Safety rules (read first)

These apply whatever browser route you use.

1. **Never hardcode, paste or log passwords or API tokens.** Ask the user to type the password into the login form themselves, or read it from an environment variable (for example `CPANEL_USER`, `CPANEL_PASS`). Never put a password in a prompt, a script file, a commit, a screenshot caption or your reply.
2. **Stop after one failed login.** cPanel servers usually run CSF or cPHulk, which block the client IP after a few failed attempts. If the first login fails, stop and ask the user to check the username format and password. Do not loop through guesses.
3. **Ask before anything destructive or hard to undo.** Get the user's explicit yes before you delete or overwrite files, drop or empty a database, change DNS records, change firewall rules, restart services, restore a backup, change PHP versions on a live site, or change account passwords. Say exactly what will change first.
4. **Don't echo secrets you read.** Config files such as `wp-config.php`, `.env` or `config.php` hold database passwords and keys. If you read one, report only what the task needs and mask secret values (for example `DB_PASSWORD=****`).
5. **Local network hosts need a local browser.** A server on a private address (192.168.x.x, 10.x.x.x, 172.16-31.x.x) is only reachable from a browser on the same network. A cloud-hosted agent browser cannot reach it.
6. **Self-signed certificates are the user's call.** If the browser shows a certificate warning, tell the user and let them decide whether to proceed. Don't bypass it silently on a server you haven't confirmed is theirs.

## Prerequisites

Pick one browser route.

**Option A: browser-use CLI**
```bash
browser-use doctor    # Verify browser-use is installed and working
```

**Option B: Playwright Python** (use when browser-use isn't available, or when you need `page.evaluate()` for UAPI calls)
```bash
uvx --with playwright python3 --version   # verify uvx is available
python3 -m playwright install chromium    # install the browser once
```

**Option C: the agent's own browser tools.** The same steps apply: open the URL, read the page, click, type, upload. Map each `browser-use` command below to your tool's equivalent.

## Authentication

cPanel runs HTTPS on port 2083. Connect via the server IP or its real hostname, not a domain that may point somewhere else through `/etc/hosts`.

**Username format:** some hosts require `username@domain.com` instead of plain `username`. If the login says "login is invalid", ask the user which format their host uses before trying again (see safety rule 2).

```bash
# 1. Open the login page
browser-use open "https://<ip-or-hostname>:2083"

# 2. Inspect the login form
browser-use state

# 3. Fill the username; the password comes from the user or an env var
browser-use input <user-index> "$CPANEL_USER"
browser-use input <pass-index> "$CPANEL_PASS"
browser-use click <login-button-index>

# 4. Confirm the login worked
browser-use wait text "cPanel"
browser-use screenshot
```

If your browser tool can hand the password field to the user (a secure form or a "take control" step), prefer that over typing the password yourself.

After login, every cPanel URL contains a session token in the form `cpsess<TOKEN>`. Extract it once and reuse it for direct navigation:

```bash
browser-use eval "window.location.href"
# → https://<ip>:2083/cpsess1234567890/frontend/jupiter/index.html
#                          ^^^^^^^^^^^^ this is the token
```

The URL also tells you the theme: `/jupiter/` (cPanel 96+) or `/paper_lantern/` (older). Use it in every path below.

Treat the `cpsess` token as a secret for the life of the session: don't paste it into public logs or replies.

## File Manager: upload files

The most frequent deployment task.

```bash
browser-use open "https://<ip>:2083/cpsess<TOKEN>/frontend/jupiter/filemanager/index.html?dir=/home/<user>/public_html/target/"
browser-use wait selector ".filemanager"
browser-use state

# Click the Upload toolbar button
browser-use click <upload-button-index>

# In the upload panel, attach the local file
browser-use state
browser-use upload <file-input-index> "/absolute/local/path/to/file.php"
browser-use wait text "100%"
browser-use screenshot
```

If a file with the same name already exists, File Manager may offer to overwrite it. That is a destructive change: confirm with the user first (safety rule 3).

**Multiple files:** zip them locally, upload the zip, then extract it from the File Manager context menu.

```bash
# Run locally, not in the browser
zip -j /tmp/deploy.zip /path/to/file1.php /path/to/file2.php
```

Upload `/tmp/deploy.zip`, right-click it, then choose Extract. Extracting over existing files overwrites them, so confirm first.

## File Manager: edit a file in place

```bash
browser-use open "https://<ip>:2083/cpsess<TOKEN>/frontend/jupiter/filemanager/index.html?dir=/home/<user>/public_html/"
browser-use state

# Right-click the target file
browser-use rightclick <file-row-index>
browser-use state   # Context menu: find "Edit" or "Code Editor"
browser-use click <edit-index>

browser-use wait selector ".code-editor"
```

Before saving an edit to a live file, show the user the change and get their yes. For large or binary files, uploading is more reliable than in-browser editing.

## cPanel Terminal (in-browser shell)

> **Headless limitation:** the Terminal is a WebSocket-backed xterm.js session. In headless Chromium the handshake completes but **keyboard input is silently dropped**, so commands never reach the shell. The page looks loaded but nothing runs.
>
> Use the UAPI approach below for file reads and writes. Use the Terminal only in a headed (visible) browser where the user can confirm it responds.

```bash
browser-use open "https://<ip>:2083/cpsess<TOKEN>/frontend/jupiter/terminal/index.html"
browser-use wait selector ".xterm"
browser-use click <terminal-index>
browser-use type "ls /home/<user>/public_html/\n"
browser-use screenshot
```

Typical uses when headed:
- Extract an uploaded zip: `unzip /home/<user>/public_html/deploy.zip -d /home/<user>/public_html/target/`
- Run Composer: `php composer.phar install`
- Check logs: `tail -n 50 /home/<user>/public_html/error_log`
- Set permissions: `chmod 644 /home/<user>/public_html/config.php`

Commands that delete, move over or restart anything follow safety rule 3.

## UAPI via session token (preferred for file operations)

Once logged in, the browser's session cookie lets you call cPanel's UAPI directly with `fetch()`. No separate API token is needed, and it works headless.

```python
# cpanel_task.py — run with: uvx --with playwright python3 cpanel_task.py
import asyncio, os
from playwright.async_api import async_playwright

HOST = os.environ["CPANEL_HOST"]
USER = os.environ["CPANEL_USER"]
PASS = os.environ["CPANEL_PASS"]   # never hardcode

async def uapi(page, token, module, func, params):
    return await page.evaluate("""
        async ([token, module, func, params]) => {
            const r = await fetch(`/${token}/execute/${module}/${func}`, {
                method: 'POST',
                headers: {'Content-Type': 'application/x-www-form-urlencoded'},
                body: new URLSearchParams(params).toString()
            });
            return await r.json();
        }
    """, [token, module, func, params])

async def main():
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=True)
        # Only set ignore_https_errors=True if the user has OK'd a self-signed cert
        ctx = await browser.new_context()
        page = await ctx.new_page()

        await page.goto(f"https://{HOST}:2083", wait_until="domcontentloaded")
        await page.wait_for_timeout(3000)
        await page.fill('#user', USER)
        await page.fill('#pass', PASS)
        await page.evaluate("document.querySelector('#login_form').submit()")
        await page.wait_for_load_state("networkidle", timeout=30000)
        await page.wait_for_timeout(3000)

        token = next((s for s in page.url.split("/") if s.startswith("cpsess")), None)
        if not token:
            # One failed login only: stop here (CSF/cPHulk lockout risk)
            raise SystemExit("Login failed or token not found. Check credentials before retrying.")

        # Read a file (mask any secrets before showing it)
        res = await uapi(page, token, "Fileman", "get_file_content",
                         {"dir": f"/home/{USER}/public_html", "file": "index.php"})
        if res.get("status") == 1:
            print(res["data"]["content"][:500])

        # Write / overwrite a file: only after the user has approved the change
        # await uapi(page, token, "Fileman", "save_file_content",
        #            {"dir": f"/home/{USER}/public_html", "file": "index.php",
        #             "content": "<?php // updated"})

        await browser.close()

asyncio.run(main())
```

**UAPI Fileman endpoints** (POST to `/<token>/execute/Fileman/<endpoint>`):

| Endpoint | Parameters | Purpose |
|----------|-----------|---------|
| `get_file_content` | `dir`, `file` | Read file contents |
| `save_file_content` | `dir`, `file`, `content` | Write or overwrite a file (confirm first) |
| `list_files` | `dir` | List a directory |
| `create_directory` | `path` | Create a directory |

Responses look like `{"status": 1, "data": {...}}` on success and `"status": 0` with `errors` on failure.

## MySQL databases

```bash
browser-use open "https://<ip>:2083/cpsess<TOKEN>/frontend/jupiter/sql/index.html"
browser-use state

# Create a database
browser-use input <new-db-name-index> "dbname"
browser-use click <create-db-button-index>

# Create a user (ask the user for the password or generate one and hand it to them privately)
browser-use scroll down
browser-use input <new-user-index> "dbuser"
browser-use input <new-pass-index> "$DB_PASS"
browser-use click <create-user-button-index>

# Assign the user to the database
browser-use scroll down
browser-use select <user-dropdown-index> "cpanelusername_dbuser"
browser-use select <db-dropdown-index> "cpanelusername_dbname"
browser-use click <add-user-to-db-button-index>
```

Deleting a database or user, or removing privileges, needs the user's yes first.

## PHP version (MultiPHP Manager)

```bash
browser-use open "https://<ip>:2083/cpsess<TOKEN>/frontend/jupiter/multiphp_manager/index.html"
browser-use state
# Select the domain row, choose the version, click Apply (confirm first: it changes the live site)
```

## WHM (server admin, port 2087)

WHM is for root and reseller operations. Same workflow, different port, and the same login rules: one failed attempt, then stop.

```bash
browser-use open "https://<ip>:2087"
```

Common WHM paths (full list in `references/cpanel-reference.md`):
- CSF Firewall: Plugins > ConfigServer Security & Firewall
- IP whitelist: CSF > Allow IP
- PHP global config: Software > EasyApache 4
- Service status: Server Status > Service Status

Firewall changes and service restarts follow safety rule 3.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Redirected to login mid-session | Session expired: sign in again and extract the new `cpsess` token |
| Login says "login is invalid" | Stop. Ask the user whether the host wants `user` or `user@domain.com` before one more try |
| Your IP is suddenly refused | CSF/cPHulk blocked it after failed logins. The user (or host) whitelists it in WHM > CSF > Allow IP, or waits for the block to expire |
| Upload stuck at 0% | Check the size limit in PHP INI Editor; use UAPI `save_file_content` for text files |
| Terminal loads but commands do nothing | Expected in headless mode. Use UAPI instead |
| Terminal shows "WebSocket error" | Terminal is disabled in WHM > Service Configuration. Use UAPI instead |
| `browser-use state` shows no elements | Page still loading: `browser-use wait text "cPanel"` first |
| Certificate warning | Tell the user; proceed only if they confirm the server is theirs |
| `cpsess` token not in URL | Wait 2-3 more seconds after `networkidle` before reading the URL |

```bash
# If the browser session breaks
browser-use close
browser-use open "https://<ip>:2083"
```
