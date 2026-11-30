# LeapSync — carry your Claude work across PCs on one external drive

**[한국어 README](README.ko.md)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/leapsync-lockup-reverse.svg">
  <img src="docs/images/leapsync-lockup.svg" alt="LeapSync" width="360">
</picture>

**Leap to the next PC and keep working.** Keep your projects on an external drive, and LeapSync moves your Claude Code conversation history, auto memory and the Claude desktop app's session list between the drive and each PC. Start on your home PC, plug the drive into your work PC, and pick up the same sessions.

> LeapSync is an independent project and is not affiliated with or endorsed by Anthropic. Claude is a trademark of Anthropic.
> The LeapSync window is in Korean.

<p>
  <img src="docs/images/window-light.png" alt="LeapSync window, light" width="380">
  <img src="docs/images/window-dark.png" alt="LeapSync window, dark" width="380">
</p>

## Who it's for

- You use Claude Code on two or more machines: home and work PC, desktop and laptop.
- Your sessions run on your own PCs, not in the cloud, and your projects live on an external drive.
- You want to pick up yesterday's conversation from the other PC right where you left it.

I built it for going back and forth between home and work.

## What it does

| Button | What happens |
| --- | --- |
| **작업 시작** (Start) | Brings the drive's conversation history, memory and app session list onto this PC, then opens the Claude app |
| **작업 종료** (End) | Waits for the Claude app to close, saves everything to the drive, and safely ejects it |
| **사용 중** (In use) | If the drive can't be ejected, shows which programs are using it and closes them |

- Drive letters can differ between PCs (E: at home, F: at work). LeapSync rewrites the paths for you.
- Nothing is deleted. Files are backed up before they are overwritten, and the newer copy wins.
- No installer. One `LeapSync.exe` on the drive is all you need.
- Light and dark themes, following your Windows setting by default.

## Requirements

- Windows 10 or 11
- The Claude desktop app, signed in, with the **Code** tab opened once
- An external drive (USB stick, external SSD or HDD)

## First run

1. Download **LeapSync-x.y.z.zip** from [Releases](https://github.com/Jaem-Shin/leapsync/releases) and copy **LeapSync.exe** to your external drive.
2. Run it. It says “새 작업 공간을 만듭니다” (Create a new workspace). Click **만들기** (Create).
   Run from the root of the drive, it creates a `Workspace` folder.
3. Name this PC (for example, Home PC). It can also add a desktop shortcut.

LeapSync is not code-signed, so Windows may show “Windows protected your PC”. Click **More info → Run anyway**.

<p>
  <img src="docs/images/first-run-light.png" alt="First run" width="380">
</p>

## Every day

| When | Steps |
| --- | --- |
| Start | Plug in the drive → LeapSync → **작업 시작** |
| Finish | LeapSync → **작업 종료** → “드라이브를 뽑아도 됩니다” (safe to unplug) → unplug |

Keep your projects inside the workspace folder and open Claude in those folders. Conversations opened outside the workspace are not carried.

A day with LeapSync:

1. Morning: plug the drive into your work PC and press **작업 시작** (Start). Last night's conversations from home are in the Claude app's sidebar.
2. Leaving work: press **작업 종료** (End). Close the Claude app (or press **Claude 끄기** in the window); LeapSync saves today's conversations to the drive and ejects it.
3. At home: plug it in and press **작업 시작** again. Pick the session you had open at work and keep going.

Left: Start. Right: End. Each step is captioned in the animation, and the dark button in the window is the one to press next.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/demo-start-dark-en.gif">
    <img src="docs/images/demo-start-light-en.gif" alt="Start: plug in the drive from your work PC, press Start, LeapSync brings the conversations and session list onto this PC and opens Claude" width="400">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/demo-end-dark-en.gif">
    <img src="docs/images/demo-end-light-en.gif" alt="End: press End, LeapSync waits for Claude to close, saves to the drive and ejects it" width="400">
  </picture>
</p>

## On another PC

1. Install the Claude desktop app, sign in, and open the Code tab once.
2. Open **Workspace\LeapSync.exe** on the drive.
3. Click **PC 미등록** (PC not registered) to name this PC, then **작업 시작**.

## What carries over

| Carried | Not carried |
| --- | --- |
| Claude Code conversation history and auto memory opened inside the workspace, the desktop app's session list | App sign-in (per PC), app settings, conversations opened outside the workspace |

## Good to know

- Moving the desktop app's session list uses the app's local files. Anthropic does not officially support this, so it may stop working after an app update. Your conversation history stays on the drive either way.
- Work on one PC at a time. If you unplug without **작업 종료**, that PC's conversations are not on the drive yet; your files are safe.
- Conversation history is stored on the drive as is. Consider encrypting the drive (for example BitLocker To Go).
- LeapSync keeps its own data in the workspace's `_claude` folder. Don't edit it by hand.

## Update or uninstall

- **Update**: replace the workspace's `LeapSync.exe` with the new one. The rest updates itself on the next run.
- **Uninstall**: delete the desktop shortcut and `%LOCALAPPDATA%\LeapSync`. Your workspace folder stays as it is.

## License

[PolyForm Noncommercial License 1.0.0](LICENSE.txt). Free for personal and other noncommercial use, including modification. For commercial use, please get in touch: https://aselp.com/about/#contact

---

LeapSync by [aselp](https://aselp.com)
