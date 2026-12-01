# usb2ip: Installation & Assembly Manual

The usb2ip lets a Windows laptop talk to a USB ECU over WiFi, with no cable to the car. It plugs into the ECU's USB lead, makes its own WiFi network, and passes the ECU's USB connection to the laptop using the standard USB/IP protocol, so the ECU's own tuning software works as if the ECU were plugged in. It also shows live engine gauges in a phone's browser, logs data, reads fault codes, and can send the ECU's values to a can2gauge. When you do want a cable, a laptop plugged into its USB-C piggyback port gets the ECU directly.

This manual covers fitting and wiring the board, joining it from a laptop and a phone, and the first setup. It covers the usb2ip board with firmware **2.1**. Ignitron is the ECU it was built around; MaxxECU, Link (G4X / G5), Haltech (Elite / Nexus) and ECUMaster EMU PRO are supported too.

<!-- github-only -->
> [!TIP]
> A print-ready copy of this manual is in this folder: **[usb2ip-Installation-Manual.pdf](usb2ip-Installation-Manual.pdf)**. The full product README, with the protocol notes and every tab explained, is [here](../README.md).
<!-- /github-only -->

## Contents

<!-- toc -->
- [Before You Start](#before-you-start)
  - [What You'll Need](#what-youll-need)
  - [Tools You'll Need](#tools-youll-need)
  - [The Order of Work](#the-order-of-work)
- [How It Goes Together](#how-it-goes-together)
- [Plugs & Pins](#plugs--pins)
  - [Power Plug (2-pin)](#power-plug-2-pin)
  - [USB Ports](#usb-ports)
  - [Leads and Plugs](#leads-and-plugs)
- [Wiring It In](#wiring-it-in)
  - [Good Practice](#good-practice)
  - [Connections](#connections)
- [First Power-Up & Setup](#first-power-up--setup)
  - [Status LED](#status-led)
  - [Connect to the usb2ip](#connect-to-the-usb2ip)
  - [Set Up the Laptop (Windows)](#set-up-the-laptop-windows)
  - [Settings](#settings)
  - [Factory Reset](#factory-reset)
- [Final Checks](#final-checks)
- [Firmware Updates](#firmware-updates)
- [Troubleshooting](#troubleshooting)
- [Specifications](#specifications)
- [Support](#support)
- [Disclaimer](#disclaimer)
<!-- /toc -->

## Before You Start

### What You'll Need

| Part | Notes |
|---|---|
| The usb2ip board | Fitted somewhere dry inside the car, within reach of the ECU's USB lead |
| A 2-pin power lead | JST PH 2-pin: 12 V and ground |
| The ECU's USB lead | The lead you'd normally plug into the laptop: it plugs into the usb2ip's USB-A port instead |
| A Windows laptop | With the ECU's own tuning software and USB driver already working over a cable |
| A phone (optional) | For the live gauges, logging and fault codes in the browser |

### Tools You'll Need

- JST PH crimp tool (or a fine open-barrel crimper) if you're making up the power lead
- Wire strippers, solder or good crimp splices, heat-shrink, cable ties
- A multimeter (to find ignition 12 V and check the power lead)
- Admin rights on the laptop, to install the USB/IP client

### The Order of Work

1. Check the laptop talks to the ECU over a normal USB cable first. That proves the tuning software and driver.
2. Make up the power lead and check it with a meter.
3. Fit the board, plug in power and the ECU's USB lead.
4. Install the USB/IP client on the laptop.
5. Join the usb2ip's WiFi, attach the ECU, and open the tuning software.

## How It Goes Together

The usb2ip is a single board with four connectors:

| Connector | What it's for |
|---|---|
| **Power plug** (JST PH 2-pin) | 12 V and ground from the car |
| **USB-A port** | The ECU's USB lead plugs in here. Its 5 V is switched by the board and current-limited |
| **USB-C piggyback port** (the vertical one) | A laptop plugged in here is connected straight to the ECU, at full speed, with the WiFi bridge stepped out of the way |
| **USB-C programming port** (the flat, horizontal one) | Flashing and the serial console, and bench power. Not needed in the car |

There are also **BOOT** and **RESET** buttons and a **status LED** (see [Status LED](#status-led)).

How the ECU gets used:

- **At power-up** the USB-A port is **off** and the WiFi network is up. Nothing is pushed onto the ECU's USB until something asks.
- **A phone or laptop joins the WiFi**: the port turns on and the ECU is connected to the usb2ip (the WiFi bridge).
- **A laptop is plugged into the USB-C piggyback port**: the ECU is switched straight to the laptop. The WiFi bridge steps out of the way (a setting).
- **5 minutes with no WiFi activity**: the port turns off again, so the ECU sees an unplugged host. The WiFi network stays up, and the next phone, laptop or USB-C cable wakes it.

## Plugs & Pins

### Power Plug (2-pin)

![Power plug, JST PH 2-pin: 1 +12 V, 2 ground](../Images/manual/plug-power.svg)

| Pin | Signal | Suggested colour | Connect to |
|---|---|---|---|
| 1 | +12 V | Red | **Ignition-switched** 12 V, fused (6.5 to 24 V) |
| 2 | Ground | Black | Chassis ground, or the ECU's ground |

> [!WARNING]
> **Check the lead with a meter before you plug it in.** The board has no + / − marks by the plug, so go by the pin numbers: +12 V on **pin 1**, ground on **pin 2**. If it's ever wired the wrong way round, nothing is damaged: a diode in the supply blocks reverse polarity and the board simply doesn't power up (status LED dark). Swap the two wires and try again.

### USB Ports

| Port | Which one | Plug in | Notes |
|---|---|---|---|
| USB-A | Full-size | The ECU's USB lead | Powered only when the usb2ip is using it. One device at a time |
| USB-C piggyback | **Vertical** | A laptop, for a direct cable connection to the ECU | Plugging in switches the ECU to the laptop |
| USB-C programming | **Flat** (horizontal) | A computer, for flashing or the console | Bench power too. Either USB-C port counts as "USB-C plugged in" for the automatic switching |

### Leads and Plugs

The power lead plugs into the board through a small **JST PH (2.0 mm)** connector. It's polarised, so it only fits one way round: line the plug up with the header and push it fully home.

- **Go by the pin and the board's markings,** not the wire colour. Check any made-up lead with a meter.
- **Need a longer lead?** Extend it in the middle of the wire: solder and heat-shrink each joint, staggering the joints so they don't sit side by side.
- **Unplugging:** grip the plug body, not the wires, and ease it out straight.

## Wiring It In

### Good Practice

<!-- shared:wiring-practice -->
- **Disconnect the battery** before you cut into or splice any wiring, and reconnect it last.
- **Fuse the feed.** Take power through a fuse (a 2 A or 3 A fuse is plenty) as close as possible to where you tap into the supply.
- **Use the right supply.** Wire the usb2ip to **ignition-switched 12 V** (live only with the ignition on), not a permanent feed. The 5-minute idle timer only switches the ECU's USB port off: the board itself stays on as long as it has power.
- **Good grounds.** Use a clean, bare-metal chassis point or the car's own ground at the cluster / ECU. A poor ground is the most common cause of odd readings.
- **Splice properly.** Solder and heat-shrink, or use good-quality crimp splices. Avoid scotch-locks / T-taps: they work loose.
- **Route it safely.** Keep the loom away from ignition HT leads, coils, hot or moving parts, and tie it to existing looms. Use grommets wherever it passes through metal.
- **CAN wires.** Where there are CAN High / CAN Low wires, keep them twisted together as a pair all the way.
<!-- /shared:wiring-practice -->

### Connections

1. **Ground** (power plug, ground pin) to a good chassis ground, or the ECU's ground.
2. **+12 V** (power plug, +12 V pin) to an **ignition-switched**, fused 12 V feed. Not a permanent feed: the board stays on for as long as it has power.
3. **The ECU's USB lead** into the usb2ip's USB-A port.
4. Fit the board somewhere dry, away from heat, and tie the leads so nothing pulls on the plugs. Keep metal away from the board's antenna end where you can: every lost WiFi frame stalls the USB link.

## First Power-Up & Setup

### Status LED

| Pattern | Meaning |
|---|---|
| **Heartbeat** (a short blip every 3 s) | Standby: USB-A off, waiting for a WiFi client or USB-C |
| **Slow flash** (a blip every 1.5 s) | Nothing on USB-A |
| **Double blink** | Device connected, no traffic |
| **Fast blink** | Transferring |
| **Solid** | The ECU is handed to the laptop on USB-C |
| **Strobe** | BOOT held 3 s: factory reset armed (see [Factory reset](#factory-reset)) |

### Connect to the usb2ip

1. Turn the ignition on. The status LED shows a heartbeat.
2. On your phone or laptop, join the WiFi network **usb2ip** (open, no password).
3. Open **192.168.1.1** in the browser. The **Dashboard** shows the live gauges.
4. On the **Settings** tab, check the **ECU** card: **Auto-detect** finds an Ignitron or a MaxxECU by itself. For any other ECU, pick it here (a Haltech Elite and an EMU PRO are only recognised when picked).

<p align="center">
  <img src="../Images/ui-dashboard.png" alt="Dashboard: big RPM dial and the grid of ticked gauges" width="260">
  <img src="../Images/ui-bridge.png" alt="Settings: USB routing (Auto / USB-C / WiFi), bridge behaviour and factory reset" width="260">
</p>

> [!NOTE]
> MaxxECU, Link, Haltech and EMU PRO support is new and not yet tested on a car. An EMU PRO is reached through ECUMaster's own USBtoCAN adapter on the USB-A port, wired to the ECU's CAN bus.

### Set Up the Laptop (Windows)

The ECU appears on the laptop as a USB device, so the laptop needs the **USB/IP client** and the **ECU's own USB driver** (the one it already uses over a cable).

1. **Install the USB/IP client**: [usbip-win2](https://github.com/vadimgrn/usbip-win2). Its driver is test-signed, so from an **admin** command prompt run `bcdedit /set testsigning on`, reboot, then run `usbip.exe install` from the extracted release.
2. **Join** the **usb2ip** WiFi network.
3. **List, then attach** the ECU: `usbip list -r 192.168.1.1` should show bus id **1-1**; then `usbip attach -r 192.168.1.1 -b 1-1`.

4. **Driver**: Windows binds the ECU's existing driver by itself, and the ECU shows in Device Manager exactly as it does over a cable. For an Ignitron that's **libusb-win32 devices > Ignitron Engine Control Unit**. If Windows asks for a driver instead, run **Zadig** once and install `libusb-win32` for it. A MaxxECU uses MaxxECU's own USB driver.
5. **Open the tuning software**: it finds the ECU as if it were plugged in.
6. **Detach** when you're done: `usbip detach -p 0`.

<p align="center"><img src="../IgnitronDriver.png" width="560" alt="Device Manager with the Ignitron attached over WiFi: libusb-win32 devices, Ignitron Engine Control Unit, working properly"></p>

> [!TIP]
> The dashboard at **192.168.1.1** works whether or not a laptop is attached.

### Settings

| Card | What to check |
|---|---|
| **ECU** | Auto-detect, or your ECU picked outright |
| **WiFi access point** | A name and password, if you want one (8+ characters; blank = open). Saving reboots the board |
| **WiFi channel** | **Scan**, then move to the quietest of 1 / 6 / 11. A quiet channel matters more than a fast one |
| **USB routing** | **Auto** follows the USB-C detection. If the ECU doesn't switch the way you expect, pick **WiFi** or **USB-C** to fix it |
| **can2gauge over WiFi** | Sends the ECU's values to every can2gauge in range. The gauge listens on channel 1, so the usb2ip must be on channel 1 too |
| **Bridge behaviour** | **USB-C disables WiFi bridge**, **Restore WiFi bridge when USB-C unplugged**, and the **5-minute auto power-off** of the ECU's USB port |

Settings are kept through power cuts.

### Factory Reset

- From the web page: **Settings > Factory reset**.
- From the board: hold **BOOT** for **3 s** until the LED strobes, **release, then press it again** within 3 s.

Either way the board goes back to the open **usb2ip** network at **192.168.1.1**.

## Final Checks

- [ ] 12 V only with the ignition on, ground good, power plug checked with a meter
- [ ] The ECU's USB lead fully home in the USB-A port
- [ ] Board fitted somewhere dry, leads tied so nothing pulls on the plugs
- [ ] The laptop attaches the ECU over WiFi and the tuning software connects
- [ ] The dashboard shows live values on a phone
- [ ] A laptop on the USB-C piggyback port reaches the ECU directly (LED solid)
- [ ] WiFi channel set to the quietest of 1 / 6 / 11 (channel 1 if a can2gauge listens)

## Firmware Updates

Updates are done over WiFi from the **OTA** tab, with the car stopped:

- **Update from GitHub:** join the usb2ip to your home WiFi in the **Home WiFi (Bridge Mode)** card, put your phone on the same network, open the address the card shows, and press **Check for updates**.
- **Update from Files:** download `littlefs.bin` and `firmware.bin` from the newest `Releases/V…` folder on GitHub and upload them, **Filesystem** first, then **Firmware**.

An update holds off the 5-minute idle shutdown. If a web UI update ever stops part-way, the board serves a recovery page at its address with the same two uploads. USB is only needed for a first install, using the [Forbes Automotive Firmware Updater](https://forbes-automotive.com/pages/module-software-updater).

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No WiFi network, LED dark | No power, or the power lead wired the wrong way round | Check for 12 V on pin 1 of the plug with a meter. If it's on pin 2, swap the two wires (reverse polarity does no harm). See [Power plug](#power-plug-2-pin) |
| `usbip list` shows nothing | ECU not plugged in, or its port is off | Check the USB-A lead; open 192.168.1.1 to wake the port; the LED should double blink |
| `usbip` commands fail | Client not installed, or test signing off | Re-run `bcdedit /set testsigning on`, reboot, `usbip.exe install` |
| Windows asks for a driver | The ECU's driver isn't bound | Run Zadig once and install `libusb-win32` (Ignitron), or install the ECU's own driver |
| Tuning software drops out | A busy WiFi channel | Settings > WiFi channel: **Scan**, move to the quietest of 1 / 6 / 11 |
| ECU switches to USB-C on its own, or not at all | USB-C detection | Settings > USB routing: pick **WiFi** or **USB-C** |
| ECU goes offline after a while | 5-minute idle power-off | Keep the laptop attached, or turn auto power-off off in Bridge behaviour |
| can2gauge shows no ECU values | Different WiFi channel, or sending is off | **can2gauge over WiFi** on, and the usb2ip on channel 1 |
| Forgot the WiFi password | | Factory reset with the BOOT button ([Factory reset](#factory-reset)) |

## Specifications

| Item | Value |
|---|---|
| Supply | 6.5 to 24 V (12 V car supply, ignition-switched), fused, reverse-polarity and surge protected |
| ECU port | USB-A, 5 V switched and current-limited; full / low speed; one device at a time |
| Laptop port | USB-C piggyback (the vertical USB-C), direct to the ECU through a USB switch |
| Programming port | USB-C (the flat USB-C): flashing, serial console, bench power |
| ECUs | Ignitron, MaxxECU, Link (G4X / G5), Haltech (Elite / Nexus), ECUMaster EMU PRO (through its USBtoCAN adapter) |
| Wireless | WiFi access point **usb2ip**, 192.168.1.1; USB/IP on TCP 3240; ESP-NOW to can2gauge |
| Idle shutdown | ECU's USB port off after 5 minutes with no WiFi activity (can be turned off) |
| Controller | ESP32-S3-WROOM-1-N16R8 |
| Connectors | JST PH 2.0 mm 2-pin power; USB-A; 2 × USB-C (vertical: piggyback, flat: programming) |

## Support

<!-- shared:support -->
- **Firmware updates:** over WiFi from the module's **OTA** tab, or by USB from the [Forbes Automotive Firmware Updater](https://forbes-automotive.com/pages/module-software-updater) (Chrome or Edge on a computer).
- **Source code, releases and issues:** [Forbes-Automotive/usb2ip on GitHub](https://github.com/Forbes-Automotive/usb2ip)
- **Shop and contact:** [forbes-automotive.com](https://forbes-automotive.com)

When asking for help, include the firmware version (shown in the web interface header), your car, and a photo of the wiring at the module.
<!-- /shared:support -->

## Disclaimer

<!-- shared:disclaimer -->
Forbes Automotive is not responsible for any damage or loss to your vehicle or its contents during or after fitting the usb2ip. By using the product you confirm that you have read and understood this disclaimer and release Forbes Automotive from liability for any such damage or loss.

**ECU access.** The usb2ip passes your tuning software's connection to the ECU over WiFi, and can read and clear the ECU's fault memory itself. Writing a tune over a wireless link carries more risk than a cable: do it with the car parked, the ignition on and a steady supply, and use the USB-C piggyback port for anything critical. Forbes Automotive accepts no responsibility for a failed write, a damaged tune or anything that follows from it.

**Limitation of liability.** In no event shall Forbes Automotive be liable for any direct, indirect, incidental, consequential, special or punitive damages arising out of or in connection with the installation or use of the usb2ip, whether in contract, tort, strict liability or any other legal theory.

**Off-road use.** This product is intended for off-road and motorsport use only. It is your responsibility to check that your vehicle remains legal and roadworthy where you drive it.

**Warranty.** Forbes Automotive makes no warranties, express or implied, about the product, including any warranties of merchantability or fitness for a particular purpose. Your statutory rights are not affected.

**Open source.** The firmware and web interface are open source. If you change them, you take responsibility for what your changed version does.
<!-- /shared:disclaimer -->
