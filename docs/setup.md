# Setting up the hardware

Do these steps once. They take about 15 minutes.

1. [Give each Limelight its own USB index](#1-give-each-limelight-its-own-usb-index)
2. [Plug the cameras in](#2-plug-the-cameras-in)
3. [Add the code to your project and deploy it](#3-add-the-code-and-deploy-it)
4. [Add the cameras to your robot configuration](#4-add-the-cameras-to-your-robot-configuration)

## 1. Give each Limelight its own USB index

A Limelight 3A talks to the Control Hub over a small private network that runs through the USB
cable. Every Limelight 3A uses the **same addresses** unless you change them, so two cameras would
clash. The **USB index** setting fixes this: it chooses which addresses the camera uses.

| USB index | Camera's address | Address the Control Hub gets |
|---|---|---|
| 0 (the default) | 172.29.0.1 | 172.29.0.something |
| 1 | 172.29.1.1 | 172.29.1.something |
| 2, 3, ... (untested) | 172.29.2.1, ... | 172.29.2.something, ... |

(The Limelight documentation shows this numbering in its
[Limelight 3A quick-start](https://docs.limelightvision.io/docs/docs-limelight/getting-started/limelight-3a),
in the port-forwarding example for "id 0" and "id 1".)

For each camera, one at a time:

1. Plug **only this camera** into your laptop with its USB-C cable, and wait for the green status
   light (15 to 20 seconds).
2. Open its web interface: go to <http://limelight.local:5801> in a browser, or use the
   Limelight Hardware Manager.
3. On the **Settings** tab, find **USB Index (FIRST Tech Challenge, ROS)** at the top. Type 0
   for the first camera and 1 for the second, then press **Set USB Index**. Every camera
   on the robot must have a **different** USB index. (We've only tested two cameras. A third
   would use USB index 2, and so on: see
   [More than two cameras](../README.md#more-than-two-cameras).)
4. Check the line underneath, **Control Hub/Linux/Mac/Chromebook USB Ethernet IP Address**. It
   should now show 172.29.1.1 for USB index 1.
5. While you are there, set up the camera's pipelines as you normally would.
6. **Label the camera** with its USB index (a bit of tape is fine). You'll need to know which is
   which later.

## 2. Plug the cameras in

**Read [wiring.md](wiring.md) first.** It explains the choices below and the power rules.

1. Mount a **powered, USB 2.0-only hub** on the robot (we use a Waveshare USB-HUB-4U).
2. Connect the hub's upstream (USB-B) port to the Control Hub's **blue USB 3.0 port**.
3. Power the hub from a **COTS USB battery bank**.
4. Plug each Limelight 3A into the hub with a short USB-C to USB-A cable.
5. Secure every cable, especially the hub's power lead.

Don't plug the second camera into the Control Hub's black USB 2.0 port, and don't use a USB 3
hub. [wiring.md](wiring.md#why-a-hub-and-not-the-control-hubs-second-port) explains why.

## 3. Add the code and deploy it

Follow [integration.md](integration.md#1-copy-the-files) to copy the files into your project,
then deploy the app to your Control Hub from Android Studio.

You must do this **before** step 4. Without this code, only one camera is switched on, so the
Control Hub can only find one camera when it scans.

## 4. Add the cameras to your robot configuration

1. With both cameras plugged in, **restart the robot** (or press "Restart Robot" in the Driver
   Station menu), then **wait about 30 seconds**. This gives the code time to switch on the
   second camera.
2. On the Driver Station, open the menu and choose **Configure Robot**. Edit your configuration,
   or make a new one.
3. Press **Scan**. You should see one **Ethernet Device** for every camera.
   - If you only see one, wait another 30 seconds and scan again. Still only one? See
     [troubleshooting.md](troubleshooting.md#scan-only-finds-one-camera).
4. Each Ethernet Device is listed with its interface and address, for example
   `eth1:172.29.1.20`. Use the address to tell the cameras apart: an address starting
   **172.29.0** is the camera with USB index 0, **172.29.1** is USB index 1.
5. **Name each camera** to say where it is on the robot, for example `limelightFront` and
   `limelightBack`. These are the names you'll use in your code. (The example OpMode expects
   exactly these two names.)
6. **Save** the configuration and make it the active one.

The configuration also shows each camera's interface name (like `eth0` or `eth1`). This can
change after a reboot, and that's fine: the FTC SDK finds each camera by its address, which
never changes.

## Next

Now [run the example OpMode](integration.md#2-run-the-example) to check that both cameras work.
