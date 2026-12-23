# Upgrading from MillenniumOS

*[RRF]: RepRapFirmware
*[DWC]: Duet Web Control

This page is for a Milo 2.0, Miley 2.0 or Milo 1.5 (LDO kit) on a BTT Scylla V1.0 that runs MillenniumOS 0.5.x on RRF 3.6.x, installed from an RRF-Configs zip. It moves the machine to nxt on RRF 3.7.1 and keeps your MillenniumOS settings.

What changes:

- RRF and DWC go from 3.6.x to 3.7.1. nxt doesn't run on 3.6.x.
- [nxt](./index.md) replaces MillenniumOS. There's no configuration wizard: nxt has **Configuration** and **Calibration** tabs on its own page in DWC instead.
- nxt has its own CAM posts. MillenniumOS's post isn't for nxt.

!!! warning "Prerelease for testing"
    nxt 0.7.0 is a release candidate, and the configurations that come with it are a prerelease for testing. Keep your old SD card as it is until nxt works on your machine.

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

## Back up your SD card

Turn the machine off, take out the SD card, and copy everything on it to a folder on your computer. Then put the card away and use a new one: if anything goes wrong, you can go back to it.

From the backup, you'll need these files from the `sys` folder, if they're there:

- `mos-user-vars.g`: your MillenniumOS settings.
- `network.g`: your WiFi network settings.
- `user-config.g`: your own additions, such as calibrated steps per mm (`M92`) and backlash (`M425`).
- `touchprobe.g` and `toolsetter.g`: only to see whether you changed a pin. You'll make the same change in the new files.

`estop.g` and `trigger2.g` stay behind: the new zip has its own, which you'll turn on again.

!!! note "Going back to MillenniumOS"
    The upgrade puts RRF 3.7.1 on the board. Your old card on its own doesn't put RRF 3.6.x back, so ask on our [Discord](https://discord.gg/ya4UUj7ax2) before you go back.

---

## Install nxt on a new SD card

Follow [Installing nxt](./install.md) from [Choose your zip](./install.md#choose-your-zip) to [Connect to Duet Web Control](./install.md#connect-to-duet-web-control). Then come back here: don't change anything in nxt's Configuration yet.

The machine is now on its own `Milo` WiFi network, with you connected to it.

---

## Bring your files across

<!-- BENCH-CHECK 3: check that nxt-user-vars.g doesn't exist yet at this point (nothing writes it before Configuration is saved), so the import runs at the next boot. -->
In DWC, go to **Files → Explorer**, open the `sys` folder and click the upload button (the cloud). Upload these from your backup:

1. `mos-user-vars.g`.
2. `user-config.g`, after you've checked it on your computer: delete any `M950` lines that set up coolant, mist or AUX outputs. The new `outputs.g` sets them up, and a second `M950` for the same pin fails at boot.

Leave `network.g` for now: it comes with [joining your WiFi network](#join-your-wifi-network-again).

Then restart the board (send `M999`). As it starts, nxt imports your MillenniumOS settings and saves them in `nxt-user-vars.g`.

Open **Control → nxt → Configuration**. The touch probe, toolsetter and spindle should show your MillenniumOS values.

!!! tip "If the settings didn't come across"
    nxt imports only when there's no `nxt-user-vars.g` yet, so it won't import after its Configuration has been saved. To import again, delete `nxt-user-vars.g` from the `sys` folder in **Files → Explorer** and restart. nxt's settings then start from your MillenniumOS values again.

---

## Join your WiFi network again

The WiFi module was updated, and it may have lost your network's name and password. Send this in the console (with your network name and password):

```gcode
M587 S"your WiFi SSID" P"your WiFi password"
```

A green line means it worked. Then, in the `sys` folder, upload `network.g` from your backup, or if you didn't have one, rename `network.g.example` to `network.g`. Restart the board (send `M999`): it joins your network. [Join your WiFi network](./install.md#join-your-wifi-network-optional) says how to find its address.

---

## Touch probe, toolsetter and Safety Net

The new zip's `touchprobe.g.example`, `toolsetter.g` and Safety Net files work as before, so set them up the same way:

- If you used a touch probe, rename `touchprobe.g.example` to `touchprobe.g`.
- If you changed the pin in your old `touchprobe.g` or `toolsetter.g` (adding or removing a `!`), make the same change in the new file.
- If you used Safety Net, turn it on again: rename `estop.g.example` to `estop.g` and `trigger2.g.example` to `trigger2.g`.

Then restart the board (send `M999`). The board reads these files only as it starts.

If you turned Safety Net on again, open nxt's **Configuration** after the restart, turn on **Machine Power** and click **Save Configuration**. Until the board restarts, nxt shows the E-stop input as not set up.

---

## Check the machine and finish the setup

1. Check the machine as in [Check the machine](./install.md#check-the-machine). The new configuration may differ from your old one, so don't skip the homing and travel checks.
2. Follow [First nxt setup](./install.md#first-nxt-setup). Most of the Configuration is already filled in: check it, set the **Platform**, choose **Cancel** when nxt asks to apply the platform's files, and check the coolant outputs. Then do the Calibration steps and download nxt's CAM posts.

---

## Upgrading without a new SD card

<!-- BENCH-CHECK 4: this route is untested. Test it from a MillenniumOS 0.5.1 card, or remove this section, before the page goes live. -->
!!! warning "Untested"
    The steps above, with a new SD card, are the tested way to upgrade. This way hasn't been tested yet.

You can also upload the new zip to the card in the machine: in DWC, **Files → System → Upload System Files**, and choose the zip. It replaces the configuration files, except `user-config.g`, `network.g` and the files you renamed from `.example`. DWC then asks to install updates: click **Yes**. This flashes the WiFi module twice: once when you click Yes, and again when the board restarts.

Before the board restarts, check `user-config.g` for `M950` lines as in [Bring your files across](#bring-your-files-across). MillenniumOS's files stay on the card, and nxt imports your settings from `mos-user-vars.g` at its first boot. Then continue from [Join your WiFi network again](#join-your-wifi-network-again): your `network.g` is still on the card.

If you used Safety Net, your old `estop.g` and `trigger2.g` stay on the card too. The old `estop.g` sets up the E-stop as input 1 (`M950 J1`), and nxt checks input 0 unless you tell it otherwise. In nxt's **Configuration**, under **Machine Power**, set **E-stop input** to **gpIn 1** and click **Save Configuration**. Or delete both files and turn Safety Net on again from the new examples, as in [Touch probe, toolsetter and Safety Net](#touch-probe-toolsetter-and-safety-net).
