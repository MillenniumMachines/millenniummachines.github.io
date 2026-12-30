# Upgrading from MillenniumOS

*[RRF]: RepRapFirmware
*[DWC]: Duet Web Control

This page is for a Milo 2.0, Miley 2.0 or Milo 1.5 (LDO kit) on a BTT Scylla V1.0 that runs MillenniumOS 0.5.x on RRF 3.6.x, installed from an RRF-Configs zip. It moves the machine to nxt on RRF 3.7.1 and keeps your MillenniumOS settings.

What changes:

- RRF and DWC go from 3.6.x to 3.7.1. nxt doesn't run on 3.6.x.
- [nxt](./index.md) replaces MillenniumOS. There's no configuration wizard: nxt has **Configuration** and **Calibration** tabs on its own page in DWC instead.
- nxt has its own CAM posts. MillenniumOS's post isn't for nxt.

!!! warning "Check your mainboard and wiring first"
    **You need a BTT Scylla V1.0 mainboard.** A Milo 1.5 with the LDO kit's own mainboard, the Mellow FLY CDYv3, can't run nxt, because RRF 3.7 no longer supports that board. Stay on MillenniumOS, or replace the board with a Scylla and follow [Installing nxt](./install.md).

    The new configuration replaces your old one, and assumes your Scylla is wired as in the [Millennium Universal CNC wiring PDF](https://github.com/MillenniumMachines/Universal-Electronics-Box/blob/main/Millennium%20Universal%20CNC%20wiring.pdf). A machine that works now can still be wired differently, if its old configuration was changed to match. Compare your wiring with the PDF before you start and adjust as needed if there are differences. For a Milo 1.5, see also the wiring note in [Installing nxt](./install.md).

!!! warning "Prerelease for testing"
    nxt 0.7.0 is a release candidate, and the configurations that come with it are a prerelease for testing. Keep your backup until nxt works on your machine.

---

## What nxt keeps from MillenniumOS

MillenniumOS's configuration wizard saved your settings in `mos-user-vars.g`. At its first boot, nxt reads that file and saves the settings as its own:

- which features are on: touch probe, toolsetter and coolant control
- expert mode and tutorial mode
- the spindle, and its acceleration and deceleration times
- the coolant outputs (air, mist and flood)
- the datum tool radius and the protected move back-off
- the touch probe: its sensor, tip radius, reference position and deflection
- the toolsetter: its sensor, position and radius

Some things you set up again in nxt, as part of [First nxt setup](./install.md#first-nxt-setup):

- the toolsetter **datum**, which nxt uses to measure tools (Calibration, step 0)
- the touch probe **deflection**: nxt measures it differently, so measure it again (Calibration, step 2)
- the coolant outputs: the new configuration numbers them **Coolant (P3)** and **Mist (P4)**, which may not be the numbers MillenniumOS used

---

## Connect to your SD card

You keep using the SD card you have. You copy its files to your computer as a backup, then copy the new files onto it.

You can do both over the network with FTP, so the card stays in the machine:

1. FTP is off in the MillenniumOS configurations. Send this in the console to turn it on until the next restart:

    ```gcode
    M586 P1 S1
    ```

2. Set up FileZilla with TeamGloomy's [FileZilla guide](https://teamgloomy.github.io/filezilla.html), and connect. The host is the address you open DWC with, without `http://`. The card's files are on the **Remote site** side.

Or turn the machine off, and put the card in your computer. The steps below are the same.

---

## Back up your SD card

Over the network, do both of these. With the card in your computer, copy everything on it to a new folder instead.

**1. Your settings, with DWC.** They're all in the `sys` folder:

1. In DWC, go to **Files → System** and tick the box at the top of the list to select everything.
2. Untick the folders (`mos`, and `arborctl` if you have it). DWC can't put folders in a ZIP.
3. Right-click one of the selected files, choose **Download as ZIP**, and keep the ZIP.

**2. The whole card, with FileZilla.** This adds your jobs and macros. Close DWC, then copy everything on the card to a new folder on your computer. This can take a while. When it's done, check that the **Failed transfers** tab is empty.

!!! note "FTP can miss files"
    RRF has a bug: when a folder holds a lot of files (from about 100), the end of its file list can be cut off over FTP. Those files aren't copied, and FileZilla doesn't show an error. DWC shows the whole list, which is why your settings are downloaded there. If you have a lot of jobs, compare the `gcodes` folder in your backup with **Files → Jobs** in DWC.

!!! note "Going back to MillenniumOS"
    The upgrade puts RRF 3.7.1 on the board. Copying your backup to the card doesn't put RRF 3.6.x back on its own, so ask on our [Discord](https://discord.gg/ya4UUj7ax2) before you go back.

---

## Put nxt on the card

1. [Choose your zip](./install.md#choose-your-zip), download it, and extract it to another new folder on your computer. If your Scylla has the WiFi/Ethernet adapter, change `sys/board.txt` in that folder [as described here](./install.md#if-your-scylla-has-the-wifiethernet-adapter).
2. On the card, open the `sys` folder and add `.old` to the names of these files, if they're there. If one isn't in FileZilla's list, look in **Files → System** in DWC before you skip it: you can rename it there too. You'll set these files up again further down.
    - `network.g`, to `network.g.old`. **Don't skip this one:** with it in place, you may not be able to reach the board after the upgrade.
    - `estop.g` and `trigger2.g`
    - `touchprobe.g`
3. If you have a `user-config.g`, open it and delete any `M950` lines that set up coolant, mist or AUX outputs. The new `outputs.g` sets them up, and a second `M950` for the same pin fails at boot.
4. Copy everything in the extracted folder to the root of the card, and overwrite the files that are already there. FileZilla asks what to do with the first one: choose **Overwrite** and tick **Always use this action**.
5. Check that **Failed transfers** is empty. If it isn't, copy those files again before you go on.

`mos-user-vars.g` (your MillenniumOS settings) and `user-config.g` aren't in the zip, so yours stay. Any changes you made to other files, such as `speed.g` or `toolsetter.g`, are replaced: the old files are in your backup.

!!! warning "With the card in your computer"
    Merge the folders, don't replace them. On a Mac, **Replace** deletes the folder on the card first, with your settings in it.

??? note "Using a new SD card instead"
    You can also leave your old card as it is. Follow [Installing nxt](./install.md) with a new card up to [Connect to Duet Web Control](./install.md#connect-to-duet-web-control). Then upload `mos-user-vars.g` and `user-config.g` (without the `M950` lines above) from your backup to the `sys` folder, in **Files → Explorer**, and restart the board (send `M999`). Carry on from [Check that your settings came across](#check-that-your-settings-came-across).

---

## Start nxt

Turn the machine off and on again. It installs RRF, updates the WiFi module and restarts, as in [First boot](./install.md#first-boot). This can take 5–10 minutes.

The machine is then on its own `Milo` WiFi network. Connect to it as in [Connect to Duet Web Control](./install.md#connect-to-duet-web-control).

---

## Check that your settings came across

At its first boot, nxt imports your MillenniumOS settings and saves them in `nxt-user-vars.g`.

Open **Control → nxt → Configuration**. If **nxt** isn't under **Control**, start it in **Settings → Plugins**. The touch probe, toolsetter and spindle should show your MillenniumOS values. Don't change anything here yet.

In **Files → Explorer**, open the `macros` folder and delete the `MillenniumOS` folder, if it's there. Its macros don't work with nxt.

!!! tip "If the settings didn't come across"
    nxt imports only when there's no `nxt-user-vars.g` yet, so it won't import after its Configuration has been saved. To import again, delete `nxt-user-vars.g` from the `sys` folder in **Files → Explorer** and restart. nxt's settings then start from your MillenniumOS values again.

---

## Join your WiFi network again

The WiFi module was updated, and it may have lost your network's name and password. Send this in the console (with your network name and password):

```gcode
M587 S"your WiFi SSID" P"your WiFi password"
```

A green line means it worked. Then, in the `sys` folder, rename `network.g.old` back to `network.g`, or if you didn't have one, rename `network.g.example` to `network.g`. Restart the board (send `M999`): it joins your network. [Join your WiFi network](./install.md#join-your-wifi-network-optional) says how to find its address.

---

## Touch probe, toolsetter and Safety Net

The new zip's `touchprobe.g.example`, `toolsetter.g` and Safety Net files work as before, so set them up the same way:

- If you used a touch probe, rename `touchprobe.g.example` to `touchprobe.g`.
- If you changed the pin in your old `touchprobe.g` (now `touchprobe.g.old`) or `toolsetter.g` (in your backup), by adding or removing a `!`, make the same change in the new file.
- If you used Safety Net, turn it on again: rename `estop.g.example` to `estop.g` and `trigger2.g.example` to `trigger2.g`. On a Milo 1.5, `estop.g.example` expects the E-stop on `extin0` (PB7): if yours is on **X-MAX** as in the wiring PDF, change `C"extin0"` to `C"PC_6"` in that file first.

Then restart the board (send `M999`). The board reads these files only as it starts.

If you turned Safety Net on again, open nxt's **Configuration** after the restart, turn on **Machine Power** and click **Save Configuration**. Until the board restarts, nxt shows the E-stop input as not set up.

---

## Check the machine and finish the setup

1. Check the machine as in [Check the machine](./install.md#check-the-machine). The new configuration may differ from your old one, so don't skip the homing and travel checks.
2. Follow [First nxt setup](./install.md#first-nxt-setup). Most of the Configuration is already filled in: check it, set the **Platform**, choose **Cancel** when nxt asks to apply the platform's files, and check the coolant outputs. Then do the Calibration steps and download nxt's CAM posts.
