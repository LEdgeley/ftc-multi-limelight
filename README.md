# Multi Limelight for FTC

Use **two Limelight 3A cameras at the same time** on a REV Control Hub.

Out of the box, if you plug two Limelight 3As into a Control Hub, only one of them works. Copy
four Java files into your TeamCode, and both work, using the FTC SDK's normal `Limelight3A`
class. No extra libraries, no changes to `build.gradle`, and nothing is permanently changed on
your Control Hub.

```java
// In your OpMode's init:
MultiLimelight.waitForCameras(2, 30000);   // wait up to 30 seconds for both cameras

Limelight3A front = hardwareMap.get(Limelight3A.class, "limelightFront");
Limelight3A back  = hardwareMap.get(Limelight3A.class, "limelightBack");
front.start();
back.start();
```

Written by CalderDrones (FTC Team 21024) with AI assistance from Claude (Anthropic). Claude
wrote the code and documentation in response to the team's brief; the team tested it on a real
robot and provided the wiring and power findings.

---

## Is it legal in competition?

This method was put to the official FTC Q&A. In
[QA65](https://game-qa.firstinspires.org/boards/2027/FTC/QA/qa/65) (2026-2027 season), FIRST
said that there is no limit on the number of vision sensors, and that what this code does "does
not appear to violate R706". As always, **the final decision belongs to the Lead Robot
Inspector at each event.**

Read [docs/legality.md](docs/legality.md) before you compete with it. It explains the rules
involved and what to show your inspector.

## What you need

| | |
|---|---|
| Robot controller | A **REV Control Hub** |
| Cameras | Two **Limelight 3A**, each with a different USB index (see [More than two cameras](#more-than-two-cameras)) |
| Wiring | A **powered USB 2.0 hub** and a power source for it (see [wiring.md](docs/wiring.md)) |
| Software | The FTC SDK, using Android Studio |
| Tested with | FTC SDK 12.0 and Control Hub OS 1.1.6 |
| Other libraries | None |

## More than two cameras

We have only tested this with two cameras. The code doesn't limit how many it handles: it
switches on every Limelight interface that Android leaves off, and gives each one its own
routing rule. So there's no reason we know of why three or more shouldn't work, as long as each
camera has its own USB index (2, 3, ...) and your hub can power them all. If your team tries it,
please tell us how it goes by opening an issue.

## Getting started

1. **[Set up the hardware and cameras](docs/setup.md)**: giving each Limelight its own USB
   index, wiring, and adding the cameras to your robot configuration. Read
   **[wiring and power](docs/wiring.md)** first: two cameras need a powered USB hub.
2. **[Add the code to your project](docs/integration.md)**: copy the files, run the example
   OpMode, then use the cameras in your own code.
3. If something doesn't work, see **[troubleshooting](docs/troubleshooting.md)**.

Want to know what is going on inside? **[How it works](docs/how-it-works.md)** explains it
step by step.

## The files

All the code is in one folder,
[`TeamCode/src/main/java/org/firstinspires/ftc/teamcode/multilimelight`](TeamCode/src/main/java/org/firstinspires/ftc/teamcode/multilimelight):

| File | What it does | Do you need to read it? |
|---|---|---|
| `MultiLimelight.java` | Starts by itself when the robot app starts, finds Limelights that Android has left switched off, and switches them on. Your OpMode calls `waitForCameras()` and `getStatus()`. | Worth a read: it is short and commented. |
| `NetworkState.java` | Reads which camera interfaces exist and whether they are switched on. | Only if you are curious. |
| `AdbShell.java` | Sends commands to the Control Hub's built-in Android Debug Bridge. | No. Treat it as a black box. |
| `MultiLimelightExample.java` | An example TeleOp that shows both cameras on the Driver Station. | Yes: start here. |

## Licence

MIT: see [LICENSE](LICENSE). Copyright CalderDrones (FTC Team 21024); written with AI assistance
from Claude (Anthropic). Use it, change it and share it. If it helps your team, we'd love
to hear about it.
