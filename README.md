# Imprenta

**Print from your iPhone or iPad to a printer that has no AirPrint — by sharing it from your Mac.**

A macOS menu-bar app that advertises the printers already installed on your Mac over **AirPrint**,
so iPhones, iPads and other Macs can print to them, including old USB and network printers that
Apple's own printer sharing will not offer. No cloud, no account, no telemetry: it is an IPP proxy
and a Bonjour advertisement running on your own machine.

This repository hosts the **downloadable builds only**. The source lives in a
separate private repository.

## Download & install

1. Go to the [**latest release**](../../releases) and download `Imprenta.dmg`
   (universal — Apple Silicon and Intel, macOS 15 Sequoia or newer).
2. Open the DMG and drag **Imprenta** to your Applications folder.
3. First launch: the app isn't notarized, so macOS blocks it once. Open it, then
   go to **System Settings → Privacy & Security → "Open Anyway"**. (Or in
   Terminal: `xattr -d com.apple.quarantine /Applications/Imprenta.app`.)
4. Accept the **local network** permission prompt so the app can advertise your
   printers to other devices.

Each release lists a `sha256` you can check against your download:

```sh
shasum -a 256 Imprenta.dmg
```

## What it does

- Advertises any printer that already prints from this Mac as an AirPrint
  printer, using a local IPP proxy and a Bonjour advertisement
- Per-printer on/off, so you choose what gets shared
- Live status showing whether each printer is actually discoverable right now,
  cross-checked against real Bonjour discovery rather than assumed
- A jobs view with cancel and clear-recent, plus toner/ink levels where the
  printer reports them
- Runs from the menu bar; printers are shared only while the app is running

## Works with

**On the Mac:** anything that appears in **System Settings → Printers & Scanners** and prints — USB,
Ethernet, Wi-Fi, PostScript, PCL, a driver from the nineties, a CUPS queue you set up by hand. If
this Mac can print to it, Imprenta can share it. It does not care whether the printer speaks
AirPrint, IPP Everywhere or nothing modern at all: the Mac's own driver does the work and Imprenta
publishes the result.

**On the other end:** iPhone, iPad, other Macs, and anything else that prints over AirPrint — the
printer shows up in the normal Print sheet, with no app or profile to install on the device.

**What it is not:** a print server that runs without the Mac. Printers are shared only while
Imprenta is running and the Mac is awake.

## Requirements

- macOS 15 Sequoia or newer, Apple silicon or Intel
- A printer already installed and working in **System Settings → Printers &
  Scanners** (if this Mac can print to it, Imprenta can share it)
- The Mac and the printing device on the same network

## Good to know

- **Trusted networks only.** Sharing a printer starts an unauthenticated
  listener on your network, exactly like a real network printer: anyone who can
  reach it can print. Don't share onto open guest Wi-Fi or a conference LAN.
- Job visibility is narrower than printing: a device can only list and cancel
  jobs it submitted through Imprenta itself. Jobs you print locally are never
  exposed, and the job owner reported over the network is a fixed placeholder,
  not your login name.
- **No telemetry.** No analytics, no crash reporting, no update check, no
  phoning home. Settings and logs stay on your Mac in
  `~/Library/Application Support/Imprenta`.
- Print jobs travel unencrypted as IPP over HTTP, which is what AirPrint
  clients expect.

## Reporting problems

Open an [issue](../../issues) or start a [discussion](../../discussions).
Logs describe your local network — please redact hostnames, IP addresses, and
document titles before pasting them.

## Licence and terms

Imprenta is free to use and comes with **no warranty of any kind**. Sharing a printer starts a
listener on your network, so please read *Good to know* above before you install it on anything but a
network you trust.

Imprenta is MIT-licensed: [`LICENSE`](LICENSE) is in this repository and ships inside every DMG
and inside the app bundle.

AirPrint, Mac, and macOS are trademarks of Apple Inc., registered in the U.S.
and other countries. Imprenta is not affiliated with, endorsed by, or certified
by Apple Inc.
