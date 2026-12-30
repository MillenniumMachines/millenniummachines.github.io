# Installing nxt

*[RRF]: RepRapFirmware
*[DWC]: Duet Web Control

This page is for a Milo 2.0, Miley 2.0 or Milo 1.5 (LDO kit) with a BTT Scylla V1.0 mainboard. It takes you from a blank SD card to:

- RepRapFirmware (RRF) 3.7.1 installed on the Scylla
- Duet Web Control (DWC) 3.7.1, the machine's web interface, on your WiFi network
- the configuration for your machine
- [nxt](./index.md) set up, with the touch probe, toolsetter and spindle

Coming from MillenniumOS? Follow [Upgrading from MillenniumOS](./upgrade_from_millenniumos.md) instead: it keeps your MillenniumOS settings.

!!! warning "Check your mainboard and wiring first"
    **You need a BTT Scylla V1.0 mainboard.** The zips on this page don't work on any other board.

    This page assumes your Scylla is wired as in the [Millennium Universal CNC wiring PDF](https://github.com/MillenniumMachines/Universal-Electronics-Box/blob/main/Millennium%20Universal%20CNC%20wiring.pdf). The default configuration only works with those connections. If yours are different, an axis may not stop at its endstop, or the E-stop may not work. Compare your wiring with the PDF before you start and adjust as needed if there are differences.

    **Milo 1.5 from LDO kit:** you can't use nxt with the kit's own mainboard, the Mellow FLY CDYv3. nxt needs RRF 3.7.1, and RRF 3.7 no longer supports that board. Replace it with a Scylla, or stay on MillenniumOS: the last zips for the FLY are in [`v12.11.26-stable`](https://github.com/MillenniumMachines/RRF-Configs/releases/tag/v12.11.26-stable).

    Wire the Scylla in a 1.5 as in the PDF, not as in [LDO's wiring guide](https://ldomotion.com/guides/milo-cnc-v15-wiring-guide), which uses other connectors.

!!! warning "Prerelease for testing"
    nxt 0.7.0 is a release candidate, and the configurations that come with it are a prerelease for testing. They aren't tested on every machine yet. If something doesn't work, or you have a suggestion, open an issue in [RRF-Configs](https://github.com/MillenniumMachines/RRF-Configs/issues) or [MOS-nxt](https://github.com/MillenniumMachines/MOS-nxt/issues).

!!! note "Public Beta"
    The RRF configurations are released as a public beta. As outlined in the repository, we take no responsibility or liability for any loss or damage caused to you or others from the use of this software, which is provided as-is.

---

## Choose your zip

Check which machine you have:

<div class="machine-grid" markdown>

![Milo 2.0, with the X motor on the end of the X axis](../milo_2.0/img/milo-2.0.jpg)
**Milo 2.0:** the whole X axis moves. The X motor is on the end of it.

![Miley 2.0, with its table on fixed X rails](../milo_2.0/img/miley-2.0.jpg)
**Miley 2.0:** only the table moves, on fixed rails. The X motor is underneath.

![Milo 1.5, on a base of aluminium extrusions](../milo_1.5/img/milo-1.5.jpg)
**Milo 1.5:** the base platform is made of aluminium extrusions.

</div>

Open the [`v23.12.26-prerelease`](https://github.com/MillenniumMachines/RRF-Configs/releases/tag/v23.12.26-prerelease) release of RRF-Configs. Under **Assets**, download the zip that matches your machine and your motor power supply:

- Milo 2.0:
    - 24V: `rrf-milo-v2.0-milo-scylla-v1.0-24v-v23.12.26-prerelease.zip`
    - 48V: `rrf-milo-v2.0-milo-scylla-v1.0-48v-v23.12.26-prerelease.zip`
- Miley 2.0:
    - 24V: `rrf-milo-v2.0-miley-scylla-v1.0-24v-v23.12.26-prerelease.zip`
    - 48V: `rrf-milo-v2.0-miley-scylla-v1.0-48v-v23.12.26-prerelease.zip`
- Milo 1.5, LDO kit:
    - 24V: `rrf-milo-v1.5-ldo-kit-scylla-v1.0-24v-v23.12.26-prerelease.zip`
    - 48V: `rrf-milo-v1.5-ldo-kit-scylla-v1.0-48v-v23.12.26-prerelease.zip`

24V or 48V is the voltage of the power supply that feeds the Scylla's motor drivers. If you aren't sure, check the label on that power supply.

Don't download **Source code**. It isn't laid out for an SD card.

The zip contains RRF 3.7.1 for the Scylla, firmware for its WiFi module, DWC 3.7.1, the configuration for your machine, and nxt.

---

## Prepare your SD card

You need a freshly formatted SD card of up to 32GB, class 4 or higher.

- 4GB or smaller: format it as FAT16.
- Larger than 4GB (up to 32GB): format it as FAT32.

---

## Extract it to the SD card

Extract the zip to the root of the SD card. Check that your unzip tool didn't put everything in a folder named after the zip. The root of the card should look like this:

```
firmware/
firmware.bin
gcodes/
macros/
sys/
www/
```

### If your Scylla has the WiFi/Ethernet adapter

Some Scyllas have TeamGloomy's [ESP32 WiFi/Ethernet adapter](https://teamgloomy.github.io/adapters_esp32eth.html), with an Ethernet port, in place of the WiFi module. It needs its own firmware. Before the first boot, open `sys/board.txt` on the SD card in a text editor and change this line:

```
wifi.moduleType = esp32
```

to:

```
wifi.moduleType = esp32eth
```

Without this change, the `Milo` network in the next step never appears.

---

## First boot

Eject the SD card, put it in the Scylla, and power the board. It installs RRF, updates the WiFi module, restarts, and then starts a WiFi network called `Milo`.

!!! note "Please be patient"
    The first boot can take 5–10 minutes. When the `Milo` network appears, it's done.

    If it hasn't appeared after 10 minutes, take the SD card out and look at it on your computer. If `firmware.bin` has **not** been renamed to `firmware.cur`, the board wasn't updated. Either way, ask for help on our [Discord](https://discord.gg/ya4UUj7ax2) and say whether the file was renamed.

---

## Connect to Duet Web Control

When the `Milo` network appears, connect to it:

```
SSID:     Milo
Password: millenniummachines
```

Then open [http://192.168.40.1](http://192.168.40.1) in a browser. Note that this is `http`, not `https`.

!!! warning
    Some browsers switch to `https://` on their own. If the page doesn't load, type the full address, `http://192.168.40.1`.

DWC is where you will control the machine from. nxt has its own page in it, under **Control → nxt**.

If **nxt** isn't under **Control**, go to **Settings → Plugins** and start it.

---

## Join your WiFi network (optional)

By default the machine runs its own `Milo` network. To put it on your WiFi network instead, open the **Console** tab, type this in the `Send code...` box (with your network name and password), and press ENTER:

```gcode
M587 S"your WiFi SSID" P"your WiFi password"
```

A green line means it worked.

Next, tell RRF to join that network instead of running its own. Go to **Files → Explorer**, open the `sys` folder, right-click `network.g.example`, choose **Rename**, and rename it to `network.g`.

For a static IP address and other network settings, see `M552`, `M553`, `M554` and `M586` in the [Duet3D G-code documentation](https://docs.duet3d.com/User_manual/Reference/Gcodes).

Restart the board (send `M999`). It now joins your network. To find its address, look in your router's list of connected devices, or [connect to the board over USB](https://teamgloomy.github.io/putty.html) with a terminal program and watch for the IP address as it connects.

!!! warning
    If DWC asks to install updates, click **Yes**. This flashes the WiFi module twice: once when you click Yes, and again when the board restarts.

### Ethernet

With the WiFi/Ethernet adapter, you can use its Ethernet port instead of WiFi. You don't need `M587`:

1. Plug in the Ethernet cable. Without it you can't reach the board after the restart.
2. In the `sys` folder, rename `network.g.example` to `network.g` if you haven't already, then click the file to edit it.
3. Change the line `M552 S1` to `M552 S1 P"ethernet"`, and click **Save**.
4. Restart the board (send `M999`). Look for its new address in your router's list of connected devices.

If you can't reach the board, take out the SD card, change the line back to `M552 S1` on your computer, and start again.

---

## Check the machine

Before you set up nxt, check that the machine reads its inputs and moves the right way. Don't home or move any axis until you reach these checks.

- **Milo 2.0 and Miley 2.0:** on [Installing RRF](../milo_2.0/install_rrf.md), work through [What the configuration sets up](../milo_2.0/install_rrf.md#what-the-configuration-sets-up), [Emergency stop (Safety Net)](../milo_2.0/install_rrf.md#emergency-stop-safety-net), [Touch probe and toolsetter](../milo_2.0/install_rrf.md#touch-probe-and-toolsetter) and [Check inputs and motion before first use](../milo_2.0/install_rrf.md#check-inputs-and-motion-before-first-use). Then come back here.
- **Milo 1.5:** work through the 1.5 manual's [Pre-Flight Checks](../milo_1.5/manual/chapters/110_pre_flight_checks.md). The 1.5 zip has the same Safety Net files as the 2.0 zips, but its `estop.g.example` expects the E-stop on `extin0` (PB7). If yours is on **X-MAX** as in the PDF, change `C"extin0"` to `C"PC_6"` in that file before you turn Safety Net on. To use Safety Net, turn it on and test it as in [Emergency stop (Safety Net)](../milo_2.0/install_rrf.md#emergency-stop-safety-net). For the touch probe and toolsetter, follow [Touch probe and toolsetter](../milo_2.0/install_rrf.md#touch-probe-and-toolsetter): the pins and the rule for the `!` are the same.

---

## First nxt setup

In DWC, open **Control → nxt**.

### Configuration

Open the **Configuration** tab. Each change applies at once, and **Save Configuration** keeps it after a restart.


1. **Board & profile:** set **Platform** to your machine (**V2.0 Milo**, **V2.0 Miley** or **Milo v1.5**). nxt then asks whether to apply that platform's homing and sys files: choose **Cancel**. Your configuration's own homing files are the right ones. Set **Motor supply** to 24 V or 48 V.
2. Under **Advanced: boot and board files**, leave **Pack load preference** set to **Off**, and don't use **Apply platform sys files**. Your configuration already sets up the board and the machine. ([Letting nxt set up the board](#optional-let-nxt-set-up-the-board-and-the-machine) is the other way, but not with this configuration.)
3. **Spindle:** spindle ID `0`. Set the acceleration and deceleration times to how long your spindle takes to reach full speed and to stop, in seconds. nxt's posts start and stop the spindle with `M3.9`, `M4.9` and `M5.9`, which wait that long.
4. **Touch probe** (if you have one): choose the sensor **Probe**, enter the probe tip radius (half the ball's diameter), and turn it on. It shows **On, not measured yet** until you measure the deflection in Calibration below. The pin's polarity is set in `touchprobe.g`. Set **Invert pin** to match it: on if the pin has a `!`, off if it doesn't. nxt sets the pin up again with this setting when you change it or the sensor number, and that lasts until the next restart. The release's `touchprobe.g` has no `!`, so **Invert pin** is off unless you added one.
5. **Toolsetter** (if you have one): choose the sensor **Toolsetter** and turn it on. Leave its position empty: with a touch probe, Calibration measures it. Its polarity is set in `toolsetter.g`: set **Invert pin** to match it, as for the touch probe. The release's `toolsetter.g` has the `!`, so **Invert pin** is on unless you removed it.
6. **Outputs: Coolant and Fans:** if you have mist or flood coolant, choose its output: **Mist (P4)** or **Coolant (P3)**, the Scylla's MIST and COOLANT outputs. Then turn on **Enable Coolant Control Feature**.
7. **Machine Power:** turn it on if you turned on Safety Net in the checks above.
8. **RGB / Work Light** (if you have an LED strip on the Scylla's RGB header): turn it on and set **LED strip count**. The configuration sets up a NeoPixel (WS2812) RGB strip of up to 60 LEDs, so nxt's strip type and colour order settings don't change it. For another strip, see the comments in `outputs.g`.
9. Click **Save Configuration**.

### Calibration

Open the **Calibration** tab. Its steps are explained in [Calibration](https://github.com/MillenniumMachines/MOS-nxt/blob/v0.7.0-dev/docs/CALIBRATION.md) in the MOS-nxt repository. Run the machine for 15–20 minutes first, without cutting, so it's warm.

1. **Step 0, Setup:** run **datum setup** (`M5016`). You need a datum tool in the spindle: a gauge pin or a ground rod. nxt measures it on the toolsetter and on a reference surface, and uses the difference to measure every tool after a tool change. Then, with a touch probe, **Enable Probe**. Click **Save datum**.
2. **Step 2:** with a touch probe, measure its deflection with a 1-2-3 block in position 1. Position 2 also measures X and Y steps per mm.
3. Steps 1 (backlash, with a dial indicator) and 3 (Z steps per mm) are optional.
4. **Step 4:** check the values and **Save**.

### CAM posts

To find your nxt version, send `echo global.nxtVersion` in the console. Open that version on the [MOS-nxt releases](https://github.com/MillenniumMachines/MOS-nxt/releases) page and download the posts for your CAM program:

- **Fusion:** `nxt-<version>-fusion-post.zip`. See the [Fusion post README](https://github.com/MillenniumMachines/MOS-nxt/blob/v0.7.0-dev/post-processors/fusion-360/README.md).
- **FreeCAD:** `nxt-<version>-freecad-post.zip`. See the [FreeCAD posts README](https://github.com/MillenniumMachines/MOS-nxt/blob/v0.7.0-dev/post-processors/freecad/README.md).

Each zip has the post and the machine files for the Milo and Miley.

### Machine power after a restart

With Safety Net on, machine power is **off** after every boot. To turn it on, check the machine is safe, then press **Activate** on nxt's **Status** tab, or send `M80.9` and press **Activate**.

---

## Optional: let nxt set up the board and the machine

nxt also has board and machine packs for the Milo and Miley on a Scylla. At every boot they set up the pins, drivers, motor currents, fans, outputs, probes, travel and endstops, in place of those parts of `config.g`. They can help with a machine whose configuration is old or edited by hand.

<!-- RELEASE-CHECK: the README anchor below exists once MOS-nxt's docs/install-routes PR (#173) is merged. -->
Packs and a full configuration from these zips don't mix: loading the packs on top of it clashes. To use the packs instead, follow [Letting nxt set up the board and machine](https://github.com/MillenniumMachines/MOS-nxt#letting-nxt-set-up-the-board-and-machine-packs) in the MOS-nxt README. Apply platform sys files replaces your homing files and `board.txt`, so back up `0:/sys` first.
