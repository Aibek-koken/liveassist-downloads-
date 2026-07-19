# LiveAssist AI — Downloads

Official desktop builds for **LiveAssist AI**, a private real-time knowledge
assistant for customer-facing teams. Ask a question with a global hotkey and get
a concise, source-cited answer from your company documents — without leaving the
call.

This repository hosts the published installers only. Get the latest build from
the [**Releases**](https://github.com/Aibek-koken/liveassist-downloads-/releases/latest)
page, or use the direct links below.

## Download

| Platform | Architecture | File |
|---|---|---|
| **macOS** | Apple Silicon (arm64) | [`LiveAssist-AI-macOS-arm64.dmg`](https://github.com/Aibek-koken/liveassist-downloads-/releases/latest/download/LiveAssist-AI-macOS-arm64.dmg) |
| **Windows** | x64 | [`LiveAssist-AI-Windows-x64-Setup.exe`](https://github.com/Aibek-koken/liveassist-downloads-/releases/latest/download/LiveAssist-AI-Windows-x64-Setup.exe) |
| **Linux** | x86_64 · AppImage | [`LiveAssist-AI-Linux-x86_64.AppImage`](https://github.com/Aibek-koken/liveassist-downloads-/releases/latest/download/LiveAssist-AI-Linux-x86_64.AppImage) |
| **Linux** | amd64 · Debian/Ubuntu `.deb` | [`LiveAssist-AI-Linux-amd64.deb`](https://github.com/Aibek-koken/liveassist-downloads-/releases/latest/download/LiveAssist-AI-Linux-amd64.deb) |

> macOS builds are for **Apple Silicon (arm64)** only. Windows is **x64**.
> Linux ships as both a portable **AppImage** and a Debian/Ubuntu **`.deb`**.

The `/releases/latest/download/…` links above always resolve to the newest
published version, so they stay valid across updates.

## Verify your download

Every release includes a `SHA256SUMS.txt` covering all installers.

**macOS / Linux**

```bash
shasum -a 256 -c SHA256SUMS.txt
```

**Windows (PowerShell)**

```powershell
Get-FileHash .\LiveAssist-AI-Windows-x64-Setup.exe -Algorithm SHA256
```

Compare the printed hash against the matching line in `SHA256SUMS.txt`.

## macOS first launch

If macOS blocks the app the first time, clear the quarantine attribute:

```bash
xattr -cr "/Applications/LiveAssist AI.app"
```

## Learn more

Website: <https://liveassist.tech>
