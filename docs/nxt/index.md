# nxt

*[RRF]: RepRapFirmware
*[DWC]: Duet Web Control

nxt is the successor to [MillenniumOS](../millennium-os/index.md) 0.5.x. Like MillenniumOS, it's an add-on for RepRapFirmware (RRF) that handles work-piece probing, tool changes, toolsetting, spindle and coolant control on a Millennium Machines mill. It adds a page to Duet Web Control (DWC) with these tabs:

- **Status**: positions, the selected tool and work offset, spindle, probes and machine power.
- **Configuration**: the touch probe, toolsetter, spindle, coolant outputs and machine power. It replaces MillenniumOS's configuration wizard.
- **Calibration**: the toolsetter datum, backlash, steps per mm and probe deflection.
- **Probing**: the probing cycles, and their results pushed to a work offset.
- **Stock Preparation** (experimental): faces stock with the loaded tool, without CAM.
- **Maintenance**: axis travel and coolant run time, with service reminders.

There's also a **Tool Library**, and CAM posts for Fusion and FreeCAD.

!!! warning "Release candidate"
    nxt 0.7.0 is a release candidate. It's been tested on a few machines, not all of them. Keep a hand near your emergency stop until you know how it behaves on yours, and report problems in [MOS-nxt issues](https://github.com/MillenniumMachines/MOS-nxt/issues) or on our [Discord](https://discord.gg/ya4UUj7ax2).

## What it needs

- **RRF 3.7.1 and DWC 3.7.1.** nxt doesn't run on RRF 3.6.x. On the BTT Scylla, that's TeamGloomy's RRF 3.7.1.
- A machine that homes and moves correctly, with the touch probe and toolsetter set up in RRF. The RRF-Configs zips below do this for you.

## Zips with nxt

[RRF-Configs](https://github.com/MillenniumMachines/RRF-Configs/releases) has zips with RRF 3.7.1, DWC 3.7.1, a machine configuration and nxt for these machines, all on a BTT Scylla V1.0 mainboard, each for a 24V or a 48V motor power supply:

- Milo 2.0
- Miley 2.0
- Milo 1.5 (LDO kit)

Releases from before nxt, with MillenniumOS 0.5.1 on RRF 3.6.1, are still there for other boards.

## Where to start

- **A new machine, or a fresh SD card:** [Installing nxt](./install.md).
- **A machine running MillenniumOS 0.5.x:** [Upgrading from MillenniumOS](./upgrade_from_millenniumos.md).
- **Another machine, or your own RRF 3.7.1 configuration:** see [Installation](https://github.com/MillenniumMachines/MOS-nxt#installation) in the MOS-nxt README.

## More about nxt

The [MOS-nxt repository](https://github.com/MillenniumMachines/MOS-nxt) has the reference documentation:

- [Configuration tab](https://github.com/MillenniumMachines/MOS-nxt/blob/v0.7.0-dev/docs/CONFIGURATION_UI.md)
- [Calibration](https://github.com/MillenniumMachines/MOS-nxt/blob/v0.7.0-dev/docs/CALIBRATION.md)
- [Toolsetting](https://github.com/MillenniumMachines/MOS-nxt/blob/v0.7.0-dev/docs/TOOLSETTING.md) and [tool changes](https://github.com/MillenniumMachines/MOS-nxt/blob/v0.7.0-dev/docs/TOOLCHANGING.md)
- [G-codes and M-codes](https://github.com/MillenniumMachines/MOS-nxt/blob/v0.7.0-dev/GCODE.md)
- [Fusion post](https://github.com/MillenniumMachines/MOS-nxt/blob/v0.7.0-dev/post-processors/fusion-360/README.md) and [FreeCAD posts](https://github.com/MillenniumMachines/MOS-nxt/blob/v0.7.0-dev/post-processors/freecad/README.md)
- [Releases](https://github.com/MillenniumMachines/MOS-nxt/releases)
