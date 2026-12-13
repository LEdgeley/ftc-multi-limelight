# Adding Multi Limelight to your robot code

This page assumes you have an FTC project in Android Studio: either the official
[FtcRobotController](https://github.com/FIRST-Tech-Challenge/FtcRobotController) or a
quickstart based on it. We have tested it with FTC SDK 12.0.

1. [Copy the files](#1-copy-the-files)
2. [Run the example](#2-run-the-example)
3. [Use the cameras in your own OpModes](#3-use-the-cameras-in-your-own-opmodes)

## 1. Copy the files

1. Download this repository (green **Code** button, then **Download ZIP**), and unzip it.
2. Find the folder `TeamCode/src/main/java/org/firstinspires/ftc/teamcode/multilimelight`.
3. Copy the whole `multilimelight` folder into the **same place** in your own project, so you end
   up with:

   ```
   TeamCode/src/main/java/org/firstinspires/ftc/teamcode/multilimelight/
       AdbShell.java
       MultiLimelight.java
       MultiLimelightExample.java
       NetworkState.java
   ```

4. In Android Studio, build and deploy to your Control Hub as usual.

That's all. There is nothing to add to `build.gradle`, and no other library to install.

**If your TeamCode uses a different package** (for example `com.yourteam.teamcode`), put the
folder in your package instead, and change the first line of each of the four files from
`package org.firstinspires.ftc.teamcode.multilimelight;` to your package plus
`.multilimelight`. Android Studio can do this for you: drag the folder into your package in the
Project view and choose **Refactor**.

**You don't need to start anything.** `MultiLimelight` starts by itself when the Robot
Controller app starts, using the FTC SDK's `@OnCreateEventLoop` annotation. It then checks the
cameras every 3 seconds for as long as the app runs, whether or not an OpMode is running.

> **Using OnBot Java instead of Android Studio?** We have only tested this with Android Studio.
> The files only use the standard FTC SDK and Java, so there's no reason we know of why they
> shouldn't work in OnBot Java too. Add the four files there, keeping the `multilimelight`
> package, and build. If you try it, please tell us how it goes by opening an issue.

## 2. Run the example

Complete [setup.md](setup.md) first, so both cameras are in your robot configuration as
`limelightFront` and `limelightBack`.

1. On the Driver Station, choose the TeleOp **Multi Limelight Example** and press **INIT**.
2. The telemetry shows a line like this:

   ```
   Limelights : eth0 172.29.0.20/24 (Android); eth1 172.29.1.20/24 (set up by us)
   ```

   One camera was switched on by Android as usual; the other was switched on by this code. Both
   have an address, so both are ready.
3. Press **START**. Each camera shows `connected : true`, its frame rate, and its target (if it
   can see one).

If it doesn't look like this, see [troubleshooting.md](troubleshooting.md).

## 3. Use the cameras in your own OpModes

Each camera is a normal FTC SDK `Limelight3A`. Everything you already know about using one
Limelight works the same way for each camera. The only addition is one line in your init, to
make sure the cameras are ready before you use them:

```java
import com.qualcomm.hardware.limelightvision.LLResult;
import com.qualcomm.hardware.limelightvision.Limelight3A;
import com.qualcomm.robotcore.eventloop.opmode.Autonomous;
import com.qualcomm.robotcore.eventloop.opmode.LinearOpMode;

import org.firstinspires.ftc.teamcode.multilimelight.MultiLimelight;

@Autonomous(name = "My Auto")
public class MyAuto extends LinearOpMode {
    @Override
    public void runOpMode() {
        // Wait (up to 30 s) until both cameras have a network connection.
        MultiLimelight.waitForCameras(2, 30000);
        telemetry.addData("Limelights", MultiLimelight.getStatus());
        telemetry.update();

        // From here on, it's exactly like using one Limelight.
        Limelight3A front = hardwareMap.get(Limelight3A.class, "limelightFront");
        Limelight3A back  = hardwareMap.get(Limelight3A.class, "limelightBack");
        front.pipelineSwitch(0);   // e.g. AprilTags
        back.pipelineSwitch(1);    // e.g. game pieces
        front.start();
        back.start();

        waitForStart();

        while (opModeIsActive()) {
            LLResult tags = front.getLatestResult();
            LLResult pieces = back.getLatestResult();
            // ... use them ...
        }
    }
}
```

### What you can call

| Call | What it does |
|---|---|
| `MultiLimelight.waitForCameras(count, timeoutMs)` | Waits until at least `count` cameras have a network address, or until `timeoutMs` milliseconds pass. Returns `true` if enough cameras are ready. Call it in init, **before** `waitForStart()`. |
| `MultiLimelight.getStatus()` | A one-line description of every camera's connection, for telemetry. |
| `MultiLimelight.getCamerasReady()` | How many cameras currently have a network address. |

### Tips

- **Always wait in init, never after START.** After the robot powers up, the cameras take about
  20 seconds to boot. Once the robot app is running, the second camera was ready about 3 seconds
  later in our testing. If the robot was already on, `waitForCameras` returns straight away.
- **Check `isConnected()` before trusting a result.** If a camera loses power during a match,
  `isConnected()` turns false, but `getLatestResult()` keeps returning the **last** result it
  received, which is now old. When the camera comes back, this code reconnects it within a few
  seconds and fresh results start arriving again. You don't need to restart your OpMode.
- **Show `getStatus()` in your init telemetry.** If something is wrong, the drive team sees it
  before the match starts, not during it.

## Removing it

Delete the `multilimelight` folder and deploy. After the next reboot, the Control Hub is exactly
as it was before.
