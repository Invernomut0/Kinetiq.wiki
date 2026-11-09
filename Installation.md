# Installation

Kinetiq needs **macOS 14 Sonoma or later** and runs natively on Apple Silicon and Intel.

## 1. Download

Open the [latest release](https://github.com/Invernomut0/Kinetiq/releases/latest) and download **`Kinetiq-x.y.z.dmg`**, not the *Source code* archive. The release also contains `SHA256SUMS.txt`; to check the download, run this in the folder that holds both files:

```sh
shasum -a 256 -c SHA256SUMS.txt
```

It must print **OK**. If it does not, download again.

## 2. Install

Open the DMG, drag **Kinetiq.app** onto **Applications**, eject the disk image and start Kinetiq from `/Applications`.

## 3. First launch

Kinetiq is signed but **not notarized by Apple**, so macOS may say it cannot verify the developer. Try to open the app once, then go to **System Settings → Privacy & Security**, find Kinetiq under *Security* and choose **Open Anyway**.

If macOS still refuses this copy you downloaded yourself, remove only its quarantine flag:

```sh
xattr -dr com.apple.quarantine "/Applications/Kinetiq.app"
```

Do not use this on an app you do not trust, and never to bypass a "will damage your computer" warning.

## 4. Permissions

| Permission | Why Kinetiq needs it |
|---|---|
| **Accessibility** | To follow your drags and move windows while they wobble |
| **Screen Recording** | To capture the window being animated. Without it windows move rigidly and close with no effect |

Grant both in **System Settings → Privacy & Security**. macOS may ask you to quit and reopen Kinetiq afterwards.

Kinetiq lives in the menu bar (the wave icon). Closing its window does not quit it: use **Quit Kinetiq** in the menu.

Next: [[Getting Started]]. The full guide with every detail is in [docs/install.md](https://github.com/Invernomut0/Kinetiq/blob/main/docs/install.md).
