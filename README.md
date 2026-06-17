# Portal — releases

Public binary distribution for **[Portal](https://tryportalapp.com)**, a live,
always-on-top window into any app, screen region, or Chrome tab on macOS.

The application source is private; this repository only hosts the downloadable
builds, attached to each [GitHub Release](../../releases).

## Install

**Recommended (Terminal) — no Gatekeeper prompt:**

```sh
curl -fsSL https://tryportalapp.com/install.sh | bash
```

A `curl` download doesn't set macOS's quarantine flag, so the app opens
cleanly while the beta is still being notarized.

**Or download the DMG** from [tryportalapp.com/download](https://tryportalapp.com/download).
On first launch of the DMG build, macOS may say the app is from an
unidentified developer — open **System Settings → Privacy & Security** and
click **Open Anyway**. (Notarization is coming; it will remove this step.)

Requires macOS 14 or later · Apple Silicon & Intel.

## Updates

Portal updates itself in place via [Sparkle](https://sparkle-project.org/).
You only need to install once.

---

Questions or trouble installing? <yajurva114@gmail.com>
