# Gaffware Conduit (beta)

Conduit bridges Pioneer Pro DJ Link hardware to OSC (Open Sound Control) compatible visual software such as Resolume, TouchDesigner and Notch: BPM, beat position and track information, live from your players.

> **Beta software.** Thanks for testing! Expect rough edges, and please report anything odd.

## Download

Get the latest installer from **[Releases](https://github.com/gaffware/conduit/releases)**. The newest version is at the top.

Each release lists a SHA-256 checksum. To check your download, run this in PowerShell from the folder you downloaded it to:

```powershell
Get-FileHash .\ConduitInstaller-*.exe -Algorithm SHA256
```

### First-run warnings (expected during the beta)

The beta builds aren't code-signed yet, so Windows will be cautious:

- **"Windows protected your PC"** (SmartScreen): click **More info → Run anyway**.
- **Windows Defender Firewall prompt** showing *Unknown publisher*: allow access on **Private networks**. Conduit needs this to hear your players.

## Connecting your gear

Connect your laptop by network cable to a spare LINK port on your DJ hardware, or to the switch the hardware shares. A USB cable is not enough.

### XDJ-XZ straight to the laptop

Run one network cable from a spare LINK port on the XZ to your laptop.

![XDJ-XZ connected directly to a laptop with one network cable](docs/images/setup-xz-direct.png)

### XDJ-XZ through a switch

If you have CDJs too and no spare LINK port, plug the XZ, the CDJs and your laptop into the same network switch.

![XDJ-XZ and laptop both connected to a network switch](docs/images/setup-xz-switch.png)

### CDJs and a mixer

Plug every player, the mixer and your laptop into the same switch or hub.

![Two CDJs, a mixer and a laptop all connected to one network switch](docs/images/setup-cdj-booth.png)

## Reporting a bug

**Email [conduit@gaffware.com](mailto:conduit@gaffware.com?subject=Conduit%20bug%20report)** with your log files attached. Emailed logs stay private, and you don't need a GitHub account.

Please include:

- what went wrong, and what you expected to happen
- roughly what time it happened
- your players and mixer
- your Conduit version, shown in **About**

To find your logs, open **About > Report a bug** in Conduit and choose **Open log folder**, or paste `%APPDATA%\Gaffware\Conduit` into the File Explorer address bar. Attach the most recently dated logs, or the ones from when the problem happened.

### Prefer GitHub?

You can also open a **[bug report](https://github.com/gaffware/conduit/issues/new/choose)** here. Issues are public, and logs name your tracks, your hardware and your Windows user name, so please email the logs and mention the issue number.

## Feedback and contact

Feedback and questions are welcome at the same address: **[conduit@gaffware.com](mailto:conduit@gaffware.com)**

## Credits

Pro DJ Link protocol research by James Elliott / [Deep Symmetry](https://github.com/Deep-Symmetry). Conduit wouldn't exist without it.

---
© 2026 Gaffware. Beta builds are provided for testing only.
