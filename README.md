# Flipper Zero File Sync Pipeline

Sync files to your Flipper Zero via a git-based pipeline:

```
Openclaw (local)  →  GitHub repo  →  Working Copy (iPhone)  →  qFlipper app  →  Flipper Zero
   downloads &          push           pull on                  share files      Bluetooth
   organizes files                     phone                   via share sheet   sync
```

## How It Works

1. **Openclaw** (local agent) downloads Flipper-compatible files from community repos, organizes them into the correct SD card folder structure, and pushes to this GitHub repo.
2. **Working Copy** (iOS git client) pulls the latest changes on your iPhone.
3. **qFlipper** (iOS app) receives files via the iOS share sheet from Working Copy and syncs them to your Flipper Zero over Bluetooth.

## Folder Structure

Mirrors the Flipper Zero SD card layout:

| Folder | Purpose |
|--------|---------|
| `badusb/` | BadUSB/Rubber Ducky scripts (.txt) |
| `infrared/` | IR remote signals (.ir) |
| `ibutton/` | iButton key dumps (.ibtn) |
| `lfrfid/` | Low-frequency RFID data (.rfid) |
| `nfc/` | NFC card data (.nfc) |
| `subghz/` | Sub-GHz radio captures (.sub) |
| `music_player/` | RTTTL music files (.fmf) |
| `wav_player/` | WAV audio files (.wav) |
| `apps_data/` | App-specific data files |
| `unirf/` | Universal RF remote files |

## Community Sources

The openclaw skill knows about these popular Flipper repos:

- **[Flipper-IRDB](https://github.com/logickworkshop/Flipper-IRDB)** — Massive infrared remote database (TVs, ACs, projectors, etc.)
- **[UberGuidoZ Flipper](https://github.com/UberGuidoZ/Flipper)** — Huge collection of BadUSB, Sub-GHz, NFC, IR, and more
- **[Awesome Flipper Zero](https://github.com/djsime1/awesome-flipperzero)** — Curated list of Flipper resources
- **[FlipperZero-SubGHz](https://github.com/FalsePhilosopher/BadUSB-Playground)** — BadUSB payloads and scripts

## Usage with Openclaw

Ask the agent things like:

- "Download Samsung TV IR files from Flipper-IRDB"
- "Grab the BadUSB scripts from UberGuidoZ"
- "Add LG AC remote files to my Flipper"
- "Sync the latest NFC files from the community"
- "Download all Sony IR remotes"

The skill will fetch, organize, commit, and push automatically.

## Phone Workflow

1. Open **Working Copy** on your iPhone
2. Pull the latest changes from this repo
3. Navigate to the files you want on your Flipper
4. Tap **Share** → select **qFlipper**
5. qFlipper syncs the files to your Flipper Zero via Bluetooth

## Setup

1. Clone this repo: `git clone https://github.com/OperatOr118/flipper-sync.git`
2. Install the openclaw skill at `~/.openclaw/workspace/skills/flipper-sync/`
3. Add the repo to Working Copy on your iPhone
4. Pair your Flipper Zero with qFlipper on your iPhone
