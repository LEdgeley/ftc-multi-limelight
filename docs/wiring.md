# Wiring and power

This is how we wire two Limelight 3As to a REV Control Hub, and why. It comes from about two
weeks of bench and repeatability testing on a real Control Hub (Control Hub OS 1.1.6, 2026-2027
season). Where something hasn't been tested yet, we say so.

## Summary

- Plug a **powered, USB 2.0-only hub** into the Control Hub's **USB 3.0 (blue) port**, and plug
  the cameras into the hub. We use a **Waveshare USB-HUB-4U**.
- Power the hub from a **USB battery bank** mounted on the robot. The Control Hub's **5V aux port**
  is the other legal option.
- **Don't** plug a camera straight into the Control Hub's second USB port, and **don't** use a
  USB 3 hub.
- Give each Limelight a **different USB index** ([setup.md](setup.md#1-give-each-limelight-its-own-usb-index)).

```
USB battery bank ──(ready-made USB-to-DC-barrel cable)──> hub's DC power jack
Control Hub USB 3.0 port ──(USB 2.0 A-to-B cable)──────> hub's USB-B (upstream) port
hub's USB-A ports ──(short, good-quality USB cables)────> Limelight 1, Limelight 2
```

## Why a hub, and not the Control Hub's second port?

The Control Hub has two USB-A ports, so plugging one camera into each looks like the obvious
answer. We don't recommend it:

- **The USB 2.0 (black) port shares an internal hub with the Control Hub's Wi-Fi.** An
  electrostatic shock or a fault on that port can knock out Wi-Fi, which means losing the
  connection to the Driver Station.
- **Each Control Hub USB port is rated for 500 mA**, but a Limelight 3A can use up to about 4 W
  (about 0.8 A at 5 V). Two cameras can use about 1.6 A. They need their own power supply.

A powered hub on the USB 3.0 port solves both: the cameras get their own power, and they stay
off the bus that the Wi-Fi uses.

## Choosing a hub

| Do | Why |
|---|---|
| **Use a USB 2.0-only hub.** | If you plug a USB 3 hub into the USB 3.0 port and the fast (SuperSpeed) link ever drops, the Control Hub resets its whole USB controller, and **nothing comes back until the Control Hub reboots**. Unplugging the hub or cycling its power doesn't help. A USB 2.0 hub (or a USB 2.0-only cable) avoids this completely. |
| **Use a hub with its own power input.** | A bus-powered hub would take all the cameras' current through the Control Hub's 500 mA port. |
| **Use a hub with a 5 V input.** | Industrial hubs that need 7 to 24 V can't be powered legally: R611 only allows a USB battery pack or the 5V aux port (see [Power](#power)). |
| **Check that neighbouring ports don't share power.** | On an earlier hub we tried, plugging a camera into the port next to a running camera made the running camera reboot (the start-up current surge). Test every pair of ports you plan to use. |

**The hub we use:** the **Waveshare USB-HUB-4U**. It is
USB 2.0, with 4 USB-A ports and a USB-B upstream port, takes 5 V through a DC jack, supplies up to
1.2 A per port, and has ESD and over-current protection. It comes in a metal case with mounting
hardware. It passed all six port-pair tests, so any of its ports can be used. Its port labels
match the Control Hub's port numbering (socket 1 appears as `usb 1-1.1` in the Control Hub's log),
which helps when reading logs.

## Power

### How much

About 4 W (0.8 A at 5 V) per Limelight 3A at most, so about 1.6 A for two. **Never run two
cameras from the Control Hub's USB port alone.**

### Option 1 (recommended): a USB battery bank on the robot

A ready-made (COTS) USB battery bank, connected to the hub's power jack.

- **Why:** it keeps the cameras separate from the robot's main battery. When the drivetrain pulls
  hard and the main battery voltage sags, the cameras don't notice.
- **The rules:** R611 allows a powered USB hub to be powered from a COTS USB battery pack. R602
  says the pack must be under **100 Wh** (a 20,000 mAh bank is about 74 Wh), **securely
  mounted**, **electrically isolated** from the robot's power system, and connected with
  **unmodified COTS cables**, for example a ready-made USB-to-DC-barrel cable. Check the current
  season's manual: see [legality.md](legality.md#power-and-the-usb-hub).
- **Runtime isn't a worry.** An evening of bench testing, rebooting the cameras over and over,
  used about 9% of a 20,000 mAh bank.
- **It doesn't switch off with the robot.** Use a COTS cable with an inline switch, or unplug it
  between matches.
- **Charge it every night** before an event, and check it in the queue before each match.
- Mount it low (it's useful ballast), and make sure you can see its charge lights or reach its
  charging port without taking it off.
- **Check whether your bank has a low-current mode that switches itself off** when the current is
  small. If it does, test that it keeps the cameras powered for at least 2 hours with that mode
  disabled.

### Option 2: the Control Hub's 5V aux port

R611 also allows powering the hub from the Control Hub's 5V auxiliary power port.

- You need a lead from the aux connector to the hub's DC jack. Check what connectors both ends
  need, and **check the polarity with a multimeter** before plugging in.
- Wire size and colours must follow the wiring rules (R615 and R616 in the 2026-2027 manual).
- It costs about 0.4 Wh of the main battery per match, and the cameras then feel any sag in the
  main battery.

### Mains power supplies

Fine on the bench, but not on a competition robot.

### Important: the hub's power lead is match-critical

If the hub loses its own power (a flat bank, or a power lead that falls out), the hub **doesn't
switch off**. It quietly starts taking power from the Control Hub's USB port instead, which
overloads that 500 mA port. In our testing, when this happened with a tired main battery, one
camera rebooted and took about 20 seconds to come back. So secure the hub's power lead as well as
you can, and keep the bank charged.

## Cables and mounting

- Use **short, good-quality USB cables**. In testing, one camera once failed to connect the first
  time (a USB error) before connecting properly.
- **Secure and strain-relieve every cable**, especially the hub's power lead and the cable from
  the Control Hub to the hub. A camera that loses power takes about 20 seconds to come back.
- **Mount the hub** with its mounting hardware so it can't move.

## What our testing showed

With a Waveshare hub on the USB 3.0 port, two Limelight 3As, and mains power to the hub (with the
team's original version of this code):

| Test | Result |
|---|---|
| Normal start-up | The second camera was ready about 3 s after the robot app started. |
| Unplugging and replugging either camera | It reconnected without restarting the OpMode. The other camera never dropped. |
| Cutting all power and USB, then restoring it | Both cameras back in about 20 s (mostly the cameras' own boot time). |
| 10 reboots in a row | 10 out of 10 clean. |
| Every pair of hub ports | All six pairs passed. |

**Not tested yet:** the battery bank mounted on the robot, low-current mode, effect on loop time,
a long soak test, driving and knocks, and a low main battery.
