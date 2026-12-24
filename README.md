# Python Utilities

A small set of Python tools I wrote while learning. They are command-line
scripts first, with one Windows folder watcher and one keyboard event logger
for lab use.

## Scripts

| Script | What it does | Platform |
|---|---|---|
| `autoorganize.py` | Watches folders and moves new files into `OUTPUT_FOLDER/<extension>`. Can add itself to the Windows Run key. | Windows |
| `passwordgen.py` | Generates a password or a small dictionary file from chosen character sets. | Any |
| `zipbulk.py` | Zips a folder into one archive or one archive per file. Supports compression levels and optional passwords. | Any |
| `simplekeylogger.py` | Logs keyboard and clipboard events and posts a summary to a Discord webhook. | Windows, macOS, Linux |

## Install

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

`pyminizip` needs a C compiler on some systems. If you only need the other
scripts, install `requests`, `pyperclip`, and `pynput` instead.

## autoorganize.py

The script reads `settings.txt` in the current folder:

```text
AUTO_START: OFF
WATCH_DIRECTORIES: C:\Users\me\Downloads,C:\Users\me\Desktop
OUTPUT_FOLDER: C:\Users\me\Organized
```

Run it with:

```powershell
python autoorganize.py
```

It creates one folder per file extension inside the output folder. The
autostart option writes to
`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`. Set `AUTO_START: OFF` to
remove that entry.

## passwordgen.py

```bash
python passwordgen.py
```

The prompt asks for length and which character sets to use. It can also write
a small word list for testing.

## zipbulk.py

```bash
python zipbulk.py
```

The prompts cover the folder, one archive or one per file, compression method,
archive name, and optional password protection. Type `undo` at a prompt to go
back one step.

## simplekeylogger.py

This is a lab demo, not a product. Use it only on a machine you own or have
written permission to monitor. Do not use it to collect another person's
keystrokes or clipboard.

Set the webhook in the environment before you run it:

```bash
export DISCORD_WEBHOOK_URL="https://discord.com/api/webhooks/..."
python simplekeylogger.py
```

On PowerShell:

```powershell
$env:DISCORD_WEBHOOK_URL = "https://discord.com/api/webhooks/..."
python simplekeylogger.py
```

The script sends a summary once a minute while new input is present. It needs
network access to `ipinfo.io` for the public IP field and to Discord for the
webhook.

The webhook that was hardcoded in the original version has been removed. If
you forked or copied the old file, delete that webhook in Discord.

## Status

These are early scripts, not maintained packages. There are no automated
tests. Read the code before you run it, especially the parts that write to the
registry or read the clipboard.

## License

MIT. See `LICENSE`.
