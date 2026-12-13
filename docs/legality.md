# Is it legal to use this in competition?

**Short answer:** the official FTC Q&A says it does not appear to break the rules, but the Lead
Robot Inspector (LRI) at each event makes the final decision. Read this page, so you can explain
it to your inspector.

> This page describes the **2026-2027 (BIOBUZZ)** season. Rule numbers and wording change every
> season, so check the current competition manual and Q&A if you are reading this later.

## The question we asked

This exact method was put to the official FTC Q&A forum before the code was published:

**[QA65: "R706: Is runtime network configuration by team code 'adjusting' the Robot Controller?"](https://game-qa.firstinspires.org/boards/2027/FTC/QA/qa/65)**

In summary, the question explained that:

- R706 says the Android-based Robot Controller must not be tampered with, modified or adjusted
  in any way.
- Our team code runs inside the Robot Controller app and uses only tools already built into the
  stock Control Hub operating system.
- It switches on a second USB-Ethernet interface and adds a network route, so that the FTC SDK
  can reach a second Limelight 3A. (Normally the Control Hub only sees one Limelight 3A when two
  are connected.)
- No operating system, firmware or files are changed, and a reboot restores the stock state.

## The answer

FIRST answered (published early December 2026) that:

1. **There is no rule limiting how many webcams or optical vision sensors a robot may have**
   under R708.
2. What we described **"does not appear to violate R706"**.
3. The Q&A cannot give an absolute answer about a hypothetical robot: **the final decision on
   whether a particular robot is legal lies with the Lead Robot Inspector at each event.**

Please read the [full answer on the Q&A site](https://game-qa.firstinspires.org/boards/2027/FTC/QA/qa/65)
rather than relying on this summary.

## The rules involved

Links go to the
[2026-2027 competition manual](https://ftc-resources.firstinspires.org/ftc/archive/2027/game/cm-html#R706).

| Rule | What it is about | Why it matters here |
|---|---|---|
| **R706** | Only the listed modifications may be made to core control system devices, including the Robot Controller. | This is the rule the question was about. The code changes the hub's network settings while the robot app is running. The Q&A answer says that does not appear to violate R706. |
| **R707** | Only certain devices may be connected to the robot's control system using USB: vision devices allowed by R708, a USB hub or switch, and a REV Expansion Hub. | The Limelights connect by USB. If you need a USB hub to plug in more cameras, R707 allows one. |
| **R708** | Only vision devices natively supported by the Robot Controller app may be used, including vision coprocessors allowed by R702. | The Limelight 3A is supported natively by the FTC SDK (the `Limelight3A` class). The Q&A answer confirms there is no limit on how many. |

## Power and the USB hub

Two cameras need more current than a Control Hub USB port supplies, so you'll need a powered USB
hub (see [wiring.md](wiring.md)). Our reading of the 2026-2027 manual:

- **R707** allows a USB hub to be connected to the control system.
- **R611** allows a powered USB hub to be powered from a COTS USB battery pack or from the
  Control Hub's 5V auxiliary port. A hub that needs some other voltage (many industrial hubs
  need 7 to 24 V) can't be powered legally.
- **R602** sets the conditions for that battery pack: under 100 Wh, securely mounted,
  electrically isolated from the robot's power system, and connected with unmodified COTS
  cables.
- If you use the 5V aux port instead, the wiring rules (R615 and R616) apply to your lead.

## Why we believe it fits the spirit of the rules

- **Nothing is installed or changed permanently.** The code doesn't touch the operating system,
  firmware or any file on the Control Hub. Turning the robot off and on puts everything back
  exactly as it was.
- **It only uses tools that are already on every Control Hub** (`ip`, `dhcptool` and the
  Android Debug Bridge). Nothing is downloaded or added.
- **It is ordinary team code.** It lives in TeamCode, alongside your OpModes, and anyone can read
  it.
- **The cameras are used through the normal FTC SDK** `Limelight3A` class, the same way as one
  camera.

## At the event

We suggest that you:

1. **Bring a printout or a phone link to [QA65](https://game-qa.firstinspires.org/boards/2027/FTC/QA/qa/65).**
2. **Tell the inspector up front** that you run two Limelights, and how, rather than waiting to
   be asked. A short explanation: *"Our team code switches on the second camera's USB network
   connection while the robot app is running. Nothing is installed, and a reboot undoes it. The
   Q&A in QA65 says this does not appear to violate R706."*
3. **Have a fallback.** If an inspector rules against it, unplug the extra camera(s), and make
   sure your code still works with one camera (see
   [integration.md](integration.md#make-your-code-work-with-one-camera-too)). Another fallback
   that needs no workaround at all: one Limelight plus an ordinary UVC webcam (such as a
   Logitech C270) processed with the FTC SDK's VisionPortal.

## Disclaimer

This is not an official FIRST product, and this page is our reading of the rules and of the Q&A
answer, not a ruling. Rules can change during a season through team updates. If you are unsure,
ask the Q&A yourself or speak to your event's inspectors before the event.
