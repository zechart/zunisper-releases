<p align="center"><img src="assets/icon.png" width="140" alt="Zunisper"></p>

<h1 align="center">Zunisper</h1>

<p align="center"><b>Your personal vault for API keys, passwords and private data.<br>
Your AI agents can use your secrets. They never see them.</b></p>

<p align="center">
  <a href="https://github.com/zechart/zunisper-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/zechart/zunisper-releases?label=release&color=1E3A3F"></a>
  <img alt="macOS 14+" src="https://img.shields.io/badge/macOS-14%2B-8A9499">
  <img alt="Post-quantum" src="https://img.shields.io/badge/encryption-post--quantum-B08D57">
  <img alt="Free" src="https://img.shields.io/badge/price-free-1E3A3F">
</p>

<p align="center">
  <a href="https://github.com/zechart/zunisper-releases/releases/latest/download/Zunisper.dmg"><b>⬇ Download for Mac</b></a><br>
  <sub>Apple silicon and Intel · Signed and notarized by Apple</sub>
</p>

---

## Why Zunisper

Your keys, card numbers and company IDs are scattered across notes, `.env`
files and chats, and every time an AI agent needs one you paste it in, where
it lands in a provider's logs.

Zunisper keeps them in **one encrypted place on your Mac** and lets agents
**use** them (in a command, a config file, your clipboard) while the model only
ever receives a masked reference like `‹card ••••4242›`.

It is made for **personal security**: developers, freelancers and small
business owners who work with AI every day and do not want their private data
to travel with every prompt.

| | Without Zunisper | With Zunisper |
|---|---|---|
| Where secrets live | Notes, `.env` files, chats, screenshots | One encrypted vault |
| On disk | Often plain text | Encrypted, names included |
| When an agent needs a key | You paste it; it goes to the AI provider | The agent uses it; the provider sees `••••` |
| Lost or stolen Mac | Whatever is on it | Locked vault: unreadable |
| Future quantum computers | — | Post-quantum key protection |

## Who can read your secrets

Honest answers, because a security tool should say where it stops.

| Situation | Can your secrets be read? |
|---|---|
| Your Mac is **lost or stolen**, locked or off | **No.** The vault is locked; on disk there is only ciphertext. After a restart everything is locked. |
| Someone copies the vault files or a **backup** (iCloud included) | **No.** Without your Touch ID or your recovery words it is unreadable, also for Apple. |
| An encrypted copy is stored now and attacked with a **quantum computer** later | **No.** Keys are protected with ML-KEM-768 + X25519. |
| An **AI agent** works through Zunisper (Claude Code, Codex) | **It uses the values without seeing them.** Searches and documents come back masked, and every access is logged. Shells and interpreters are refused. |
| The vault is **locked** and an agent asks | **No.** It only gets `vault_locked`. |
| **Malware** already runs on your Mac **while the vault is unlocked** | **It could.** An open drive is readable by programs running as you, like any open file. Lock Zunisper when you step away; it locks itself with the screen, the lid and sleep. |
| You ask an agent to **type a secret into a website** | The value passes through the model. Use the clipboard and paste it yourself. |

Plain text in your notes (not the detected secrets) does reach the AI provider
when an agent reads a document.

## What it is

- **A drive named Zunisper** that appears in Finder only while you unlock it
  with Touch ID, and disappears when you lock the screen, close the lid or quit.
- **Plain files inside**: notes in Markdown, `.env` files, anything. Organize
  them as you like.
- **Encrypted on disk, file by file**, with standard, well-reviewed algorithms.
- **Post-quantum by default**: the keys that protect your vault use ML-KEM-768
  + X25519 (X-Wing), so recordings of your encrypted data stay safe even
  against future quantum computers.
- **Built for AI agents**: Claude Code and Codex find what they need through
  Zunisper's MCP server, in *Protected mode*: they get a masked reference,
  never the secret itself.

## Install

1. Download [`Zunisper.dmg`](https://github.com/zechart/zunisper-releases/releases/latest/download/Zunisper.dmg),
   open it and drag **Zunisper** to **Applications**.
2. Open Zunisper. A padlock appears in the menu bar.
3. Click it and create your vault. **Write down the 12 recovery words** and
   keep them offline: they are the only way back in if you lose this Mac.
4. Turn on Touch ID when asked.

## Store your secrets

Unlock Zunisper and open the **Zunisper** drive in Finder. A `README.md` at the
root suggests a layout:

```
projects/<name>/README.md   one folder per project, with its keys and notes
companies/                  company IDs, tax numbers, bank details
cards/                      payment cards
personal/                   your own documents
notes/  logs/  trash/
```

Write secrets the way you already do, for example in `projects/acme/README.md`:

```md
# Acme
Stripe secret key: sk_live_...
Cloudflare API token: ...
Database URL: postgres://user:password@host/db
```

**Everything documented.** The vault's own `README.md` tells agents that
nothing enters undocumented: for every key, token, login or file they add they
must write what it is, what it is for, how to use it, its scope (environment,
permissions, what it must never be used for) and its dates. Original
credential files (`.p8`, `.pem`, `.json`, `.env`, SSH keys) go in the
project's `files/<service>/` folder and are listed in the project's README.
You can edit that README; your version always wins.

Zunisper detects sensitive values by itself: API keys and tokens, private
keys, passwords, card numbers, SSN and EIN, bank accounts, credentials in URLs
and long random strings. To force any value to be treated as secret, wrap it in
`‖…‖`.

## Use it with AI agents

On first launch Zunisper registers its MCP server with **Claude Code** and
**Codex** if they are installed. Manage it in Zunisper → **Settings → Agents**.

Then just ask, in your own words:

> *"Find the Stripe key for Acme and create a test product with it."*
> *"Write the `.env` for the Acme project from my vault."*
> *"Make a folder for the new project and keep its keys there."*

What the agent sees is the normal text plus a masked reference such as
`‹api key sk_l••••4f2a #ref:ab12cd34›`. It can use the value without seeing it:

| Tool | What happens |
|---|---|
| `copy_to_clipboard` | Copies the value to your clipboard for 30 s; you paste it. |
| `run_with_env` | Runs a command (curl, stripe, wrangler…) with the value as an environment variable; the output is scrubbed. Shells and interpreters are refused. |
| `fill_template` | Writes a file on your disk (for example a `.env`) with `{{ref:ID}}` replaced. |
| `search`, `read_document`, `list_entries` | Find things; values stay masked. |
| `write_entry`, `create_folder`, `move_entry`, `delete_entry` | Keep the vault organized (deletions go to `trash/`). |

Every access is written to an audit log. While the vault is locked, agents get
only `vault_locked` and are asked to tell you to unlock it.

**Good to know:** the ordinary text of your notes does reach the AI provider
when an agent reads it; the detected secret values do not. If you ask an agent
to type a secret into a website through its browser, the value passes through
the model, so prefer the clipboard and paste it yourself.

## Backups

Zunisper → **Settings → Backup** turns on encrypted backups to iCloud Drive.
They run only when something changed, at most every 6 hours, and keep the last
10. A backup is as encrypted as the vault: without your recovery words it is
unreadable, also for Apple. To restore on a new Mac, choose **Restore from a
backup…** in the menu bar before creating a vault and enter your recovery words (12, or 24 in a vault made before 0.1.6).

## Security in short

- Contents: XChaCha20-Poly1305. File names: AES-256-SIV. Keys: HKDF-SHA256.
  Recovery words: Argon2id (256 MiB). Device and recovery keys: age with
  ML-KEM-768 + X25519.
- Keys live only in memory while unlocked and are wiped on lock. After a
  restart, everything is locked.
- Signed with Developer ID, notarized by Apple, and updated through
  EdDSA-signed updates (Settings → General → Check for Updates).

## Project status

Zunisper is at **version 0.1**, the first public build. What is solid today
and what is still on the way:

**Solid now**
- Encryption with standard, well-reviewed algorithms, and post-quantum key
  protection by default.
- A locked vault, a stolen Mac or a leaked backup reveals nothing.
- Agents working through the MCP server get masked values; shells and
  interpreters are refused; every access is logged.
- Signed and notarized builds, and signed updates.

**On the way**
- **Agent guard.** Today, while the vault is unlocked, an agent that runs
  terminal commands on its own (outside Zunisper's MCP tools) can read the
  drive directly, like any program running as you. The Agent guard will block
  that, so every agent access goes through Zunisper and its audit log.
- **Independent security review** of the format and the code. Until then, the
  design has been reviewed only by its author.
- **Detection is pattern-based.** A secret in an unusual format may not be
  recognized; wrap it in `‖…‖` to force it.
- Sync between your own devices (Mac and Windows) over the local network.

## Verify a download

Each release includes `SHA256SUMS.txt`:

```sh
shasum -a 256 -c SHA256SUMS.txt
```

## Free

Zunisper is free for everyone. This repository holds only the published builds
and the update feed. Contact: [zechart.com](https://zechart.com). If Zunisper
helps you, you can [buy me a coffee](https://buymeacoffee.com/dplopez).
