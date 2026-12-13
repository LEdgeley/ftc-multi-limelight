# Troubleshooting

Start by looking at the status line. The example OpMode shows it, or add this to your own init:

```java
telemetry.addData("Limelights", MultiLimelight.getStatus());
```

For more detail, read the log with your laptop connected to the Control Hub (see
[how-it-works.md](how-it-works.md#seeing-what-its-doing)):

```
adb logcat -d -s MultiLimelight
```

## What the status line means

| Status | Meaning | What to do |
|---|---|---|
| `not started` | The code hasn't run yet. | Check that the four files are in your TeamCode and that you deployed the app. |
| `no Limelights found` | No camera interfaces at all. | Check the cables and that each camera's light is on. Wait 20 seconds after power-up. |
| `eth0 172.29.0.20/24 (Android)` and nothing else | Only one camera is visible to the hub. | See [Only one camera appears](#only-one-camera-appears). |
| `eth1 off` | A camera is there, but not switched on yet. | Normal for a few seconds. If it stays like this, see [A camera stays off](#a-camera-stays-off). |
| `eth1 on, no address yet` | Switched on, but the camera hasn't given it an address. | Normal while the camera boots. If it stays, check that the cameras have **different USB indexes**. |
| `error: ...` | A command failed. The code tries again every 3 seconds. | If it doesn't clear, see [Errors](#errors). |
| `eth0 ... (Android); eth1 ... (set up by us)` | Both cameras are ready. | Nothing! |

## Only one camera appears

- **Check that both cameras' lights are on.** If not, check the cable and the port.
- **Unplug one camera and check the other works on its own.** Then swap them over. This shows
  whether it's a camera, a cable or a port problem.
- **Check that each camera has a different USB index** ([setup.md](setup.md#1-give-each-limelight-its-own-usb-index)).

## A camera stays off

The code only switches on a camera once Android has switched on another one. If **every**
interface is off:

- Wait 30 seconds after power-up. Android can take a while.
- Restart the robot from the Driver Station menu.
- Power-cycle the whole robot.

## Scan only finds one camera

The robot configuration Scan only finds cameras that are switched on and have an address. So:

1. Make sure the code is deployed (Scan can't find the second camera without it).
2. Restart the robot, wait 30 seconds, and check the status line (run the example OpMode's
   INIT) shows **both** cameras with an address.
3. Then scan.

## Both cameras have addresses, but one shows `connected : false`

- **Check the names** in your code match your robot configuration exactly (capital letters
  matter).
- **Check the configuration has the right address for each camera.** If you changed a camera's
  USB index after making the configuration, delete that camera from the configuration and scan
  again.
- **Make sure no camera has the same USB index as another**: two cameras with the same address will
  confuse each other.

## A camera keeps disconnecting

Look in the log for `eth1 disappeared`. That means the camera lost power or its USB
connection, rather than a software problem. Then check the wiring (see [wiring.md](wiring.md)):

- **Is the hub's own power still on?** If its battery bank is flat or its power lead is loose,
  the hub quietly falls back to the Control Hub's 500 mA USB port, which can't power two
  cameras. Charge the bank and secure the lead.
- **Are the cameras plugged straight into the Control Hub?** Each can use about 0.8 A, which is
  more than a Control Hub port is rated for. Use a powered hub.
- **Does plugging in one camera reboot the other?** Some hubs share power between neighbouring
  ports. Try other ports, or another hub.
- **Are the USB cables short, good quality, fully pushed in and held in place?**

The code reconnects a camera automatically within a few seconds of it coming back. The camera
itself takes about 20 seconds to restart.

## Nothing on USB works until the Control Hub reboots

If every USB device (cameras and hub) stops working and only a Control Hub reboot brings them
back, you are probably using a **USB 3** hub on the USB 3.0 port. When its fast link drops, the
Control Hub resets its whole USB controller. Use a USB 2.0-only hub (or a USB 2.0-only cable).
See [wiring.md](wiring.md#choosing-a-hub).

## Errors

| Error contains | Meaning |
|---|---|
| `ConnectException ... connecting to adb` | The Control Hub's adb service isn't answering. This code only works on a **REV Control Hub**, not on an Android phone used as a robot controller. |
| `adb asked for a key` | The adb service wants a security key. This happens on phones and other Android devices, not on a stock Control Hub. |
| `SocketTimeoutException` | A command was slow to reply. It's usually fixed on the next check. |

If you're stuck, open an issue on this repository and include the output of
`adb logcat -d -s MultiLimelight`, your Control Hub OS version, and your FTC SDK version.
