---
name: xurl-hermes-setup
description: Use when a user wants to install, authenticate, troubleshoot, or operate X/Twitter through the official xurl CLI from Hermes Agent or another terminal-capable AI agent. Walks users through safe setup without exposing secrets.
version: 1.0.0
author: Raj Yaligar + Hermes Agent
license: MIT
platforms: [linux, macos, windows, wsl]
metadata:
  hermes:
    tags: [xurl, twitter, x, hermes-agent, oauth2, social-media, setup]
    related_skills: [xurl, hermes-agent]
---

# xurl + Hermes Agent Setup

## Overview

This skill helps an AI agent set up the official X/Twitter API CLI, `xurl`, so Hermes Agent or another terminal-capable agent can safely operate X workflows for a user.

The goal is to let the agent help with:

- reading mentions
- reading timelines
- searching X
- drafting posts and replies
- posting after confirmation
- liking, reposting, bookmarking, following, and DMing when the user has granted the right permissions
- scheduled X research or engagement digests

The agent must never handle or expose secrets. The user enters Client ID and Client Secret directly in their own terminal.

---

## When to Use

Use this skill when the user says things like:

- "Set up xurl for me"
- "Connect X/Twitter to Hermes"
- "I want my agent to post to X"
- "Install xurl"
- "xurl command not found"
- "xurl auth status says oauth2 none"
- "I am using Termius/iPhone to set this up"
- "Can my Hermes agent use X/Twitter?"

Do not use this skill for generic social media strategy unless setup, troubleshooting, or xurl operation is involved.

---

## Hard Safety Rules

Never read, print, summarize, or inspect:

```text
~/.xurl
```

Never ask the user to paste any of these into chat:

- Client Secret
- Consumer Secret / API Secret
- Bearer Token
- Access Token
- Token Secret
- contents of `~/.xurl`

Never run xurl with verbose mode in an agent session:

```bash
xurl --verbose
xurl -v
```

Verbose mode can expose auth headers or token details.

Safe verification commands:

```bash
xurl auth status
xurl whoami
```

Credential entry must happen directly in the user's terminal, not in chat.

---

## Setup Flow

### 1. Check whether xurl is installed

```bash
command -v xurl || true
xurl --help 2>&1 | sed -n '1,40p' || true
xurl auth status 2>&1 || true
```

If `xurl` is missing, install it.

### 2. Install xurl on Linux / WSL / macOS

```bash
curl -fsSL https://raw.githubusercontent.com/xdevplatform/xurl/main/install.sh | bash
```

It usually installs to:

```text
~/.local/bin/xurl
```

Verify:

```bash
export PATH="$HOME/.local/bin:$PATH"
command -v xurl
xurl --help
xurl auth status
```

If `xurl` works only when using the absolute path, add this to the user's shell profile:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Then reload the shell:

```bash
source ~/.bashrc
```

or open a new terminal.

---

## Windows + WSL Notes

Windows and WSL are separate environments.

Installing the Linux `xurl` binary in WSL does not automatically make `xurl` available in Windows CMD or PowerShell.

### Check the active WSL distro

From Windows:

```cmd
wsl -l -v
wsl --status
```

A common issue is that `wsl` opens Docker Desktop's internal distro instead of Ubuntu. If the prompt shows `docker-desktop`, the user is in the wrong distro.

Set Ubuntu as default if needed:

```cmd
wsl --set-default Ubuntu
```

Verify inside Ubuntu:

```bash
whoami
pwd
cat /etc/os-release
command -v xurl
xurl auth status
```

### Optional: install Windows xurl.exe

If the user also wants `xurl` in CMD or PowerShell:

1. Download `xurl_Windows_x86_64.zip` from the latest xurl GitHub release.
2. Extract `xurl.exe` to:

```text
C:\Users\YOUR_USER\.local\bin
```

3. Add that folder to the Windows user PATH.
4. Open a new CMD/PowerShell and verify:

```cmd
where xurl
xurl auth status
```

---

## X Developer App Setup

Tell the user to open:

```text
https://developer.x.com/en/portal/dashboard
```

They should create or open a Project/App.

In **User authentication settings**, use:

### App permissions

Choose based on desired capabilities:

```text
Read
```

for read-only access.

```text
Read and write
```

for posting, replying, liking, reposting, following, etc.

```text
Read and write and Direct message
```

for DM support.

### Type of App

Use:

```text
Web App, Automated App or Bot
```

Do not use Native App if they need a Client Secret.

### Callback / Redirect URI

Use:

```text
http://localhost:8080/callback
```

### Website URL

If required, use a valid website URL, such as the user's website or:

```text
https://x.com
```

Then save.

---

## Client ID and Client Secret

In the X Developer Portal, tell the user to go to:

```text
Keys and tokens
```

They need the OAuth 2.0 values:

```text
Client ID
Client Secret
```

These are not the same as:

```text
API Key / Consumer Key
API Secret / Consumer Secret
Bearer Token
```

If the user cannot find a Client Secret, have them confirm the app type is:

```text
Web App, Automated App or Bot
```

Then regenerate the OAuth2 Client Secret if needed.

---

## Local xurl Auth

The user must run this in their own terminal, replacing placeholders with their real values:

```bash
xurl auth apps add my-app --client-id YOUR_CLIENT_ID --client-secret YOUR_CLIENT_SECRET
```

Then authenticate:

```bash
xurl auth oauth2 --app my-app
```

If X returns `UsernameNotFound` or a 403 during `/2/users/me`, retry with the X username:

```bash
xurl auth oauth2 --app my-app YOUR_X_USERNAME
```

Then set the default app:

```bash
xurl auth default my-app
```

Verify:

```bash
xurl auth status
xurl whoami
```

A healthy setup shows the app selected and an OAuth2 username attached. `xurl whoami` should return the user's X profile as JSON.

---

## Mobile / Termius / iPhone Setup

It is possible to drive most of this setup from an iPhone using Termius or another SSH app.

The phone becomes the control surface while the remote machine does the actual work.

Important OAuth detail:

`xurl auth oauth2` starts a local callback server on the machine where `xurl` is running:

```text
http://localhost:8080/callback
```

If the user runs the command through Termius on an iPhone, `localhost` in the iPhone browser may point to the phone, not the remote machine.

Options:

1. Easiest: run the OAuth step on the machine itself and complete the browser login there.
2. Mobile route: configure Termius local port forwarding:

```text
Local port: 8080
Destination host: localhost
Destination port: 8080
```

Then the OAuth callback can tunnel from the phone browser back to the remote machine.

After OAuth is complete, normal xurl commands can run from Termius.

---

## Common Troubleshooting

### `xurl: command not found`

Check:

```bash
command -v xurl
echo $PATH
```

If installed to `~/.local/bin`, add:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### `xurl auth status` shows `oauth2: (none)`

The app was registered, but OAuth was not completed.

Run:

```bash
xurl auth oauth2 --app my-app
xurl auth default my-app
```

Then verify:

```bash
xurl auth status
xurl whoami
```

### `401 Unauthorized`

Likely causes:

- OAuth token missing
- wrong default app
- OAuth flow was cancelled
- token expired or invalid

Check:

```bash
xurl auth status
```

Make sure the selected app has an OAuth2 username attached.

### Auth worked but commands still fail

The OAuth token may be attached to a different app profile.

Fix:

```bash
xurl auth oauth2 --app my-app
xurl auth default my-app
```

### `unauthorized_client`

The X app type is probably wrong.

Use:

```text
Web App, Automated App or Bot
```

not Native App.

### `CreditsDepleted` or API package errors

The X developer account may need billing or an API package enabled. This is handled in the X Developer Portal, not in xurl.

---

## Command Reference

### Account / profile

```bash
xurl whoami
xurl user @username
xurl user username
```

### Posting

```bash
xurl post "Hello world"
xurl reply POST_ID "Nice post"
xurl reply https://x.com/user/status/POST_ID "Nice post"
xurl quote POST_ID "My thoughts"
xurl delete POST_ID
```

### Reading, search, timelines

```bash
xurl read POST_ID
xurl read https://x.com/user/status/POST_ID
xurl search "AI agents" -n 10
xurl timeline -n 20
xurl mentions -n 10
```

### Likes, reposts, bookmarks

```bash
xurl like POST_ID
xurl unlike POST_ID
xurl repost POST_ID
xurl unrepost POST_ID
xurl bookmark POST_ID
xurl unbookmark POST_ID
xurl bookmarks -n 10
xurl likes -n 10
```

### Follow, block, mute

```bash
xurl follow @username
xurl unfollow @username
xurl followers -n 20
xurl following -n 20
xurl followers --of @username -n 20
xurl following --of @username -n 20
xurl block @username
xurl unblock @username
xurl mute @username
xurl unmute @username
```

### Direct messages

```bash
xurl dm @username "Hey"
xurl dms -n 10
```

DM commands require the right X app permissions.

### Media

```bash
xurl media upload photo.jpg
xurl media upload video.mp4
xurl media upload --media-type image/jpeg --category tweet_image photo.jpg
xurl media status MEDIA_ID
xurl media status --wait MEDIA_ID
xurl post "Check this out" --media-id MEDIA_ID
```

### Auth / app management

```bash
xurl auth status
xurl auth apps list
xurl auth apps add my-app --client-id CLIENT_ID --client-secret CLIENT_SECRET
xurl auth oauth2 --app my-app
xurl auth oauth2 --app my-app YOUR_USERNAME
xurl auth default
xurl auth default my-app
xurl auth default my-app username
xurl auth apps remove my-app
```

### Raw API access

```bash
xurl /2/users/me
xurl -X POST /2/tweets -d '{"text":"Hello world"}'
xurl -X DELETE /2/tweets/POST_ID
xurl -H "Content-Type: application/json" /2/users/me
xurl https://api.x.com/2/users/me
```

---

## Agent Operating Policy

Safe to do without confirmation:

- read profile
- read mentions
- search X
- read timelines
- look up users
- summarize posts
- draft posts/replies

Confirm first:

- post
- reply
- quote post
- DM
- delete post
- like
- repost
- follow
- unfollow
- block
- mute

Never do:

- print token files
- ask user to paste secrets into chat
- run verbose mode with auth
- expose Client Secret, Consumer Secret, Bearer Token, or `~/.xurl`

---

## Verification Checklist

- [ ] `command -v xurl` returns a path
- [ ] `xurl --help` works
- [ ] `xurl auth status` shows the intended app
- [ ] The selected app has an OAuth2 username attached
- [ ] `xurl whoami` returns the user's X profile JSON
- [ ] Agent can run a read-only test, such as `xurl search "AI agents" -n 3`
- [ ] Agent confirms before any public write action
