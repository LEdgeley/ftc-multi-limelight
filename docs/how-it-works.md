# How it works

You don't need to read this page to use Multi Limelight. It's here for anyone who wants to
understand what the code does, or to explain it to an inspector or a mentor.

## Part 1: why only one camera works

### A Limelight 3A is a network card

A Limelight 3A is a small computer with a camera. When you plug it into the Control Hub's USB
port, it doesn't appear as a webcam. Instead it pretends to be a **network card**: to the Control
Hub, it looks exactly as if someone had plugged in a USB Ethernet adapter with a cable running to
the camera. This is called **USB-Ethernet**.

The Control Hub's Android gives each of these network connections a name: `eth0` for the first,
`eth1` for the second, and so on. (We call each one an **interface**.)

The FTC SDK then talks to the camera over this little two-device network, using ordinary web
requests, like a browser asking a website for a page. For example, the SDK asks
`http://172.29.0.1:5807/results` for the latest results.

### Each camera has its own little network

Each camera runs its own tiny network with its own addresses, chosen by its **USB index**:

```
Control Hub ── eth0 ── 172.29.0.x network ── Limelight (USB index 0) at 172.29.0.1
            └─ eth1 ── 172.29.1.x network ── Limelight (USB index 1) at 172.29.1.1
```

When an interface is switched on, the Control Hub asks the camera for an address using
**DHCP** (the same thing your laptop does when it joins Wi-Fi). The camera gives it one, for
example 172.29.1.20. Now the hub and the camera can talk.

### Android only switches on one

The Control Hub runs Android 7. Android 7's Ethernet support was designed for devices with
**one** Ethernet port, so it only ever manages **one** Ethernet interface. When you plug in a
second camera, `eth1` appears, but Android leaves it **switched off**, with no address. The
camera is there, but the hub can't talk to it.

So the problem isn't the camera, the FTC SDK or the USB port. It's just one interface that
nobody switched on.

## Part 2: switching on the others

### What needs to happen

For each interface that Android left switched off, three things need to happen:

| Step | Linux command | What it does |
|---|---|---|
| 1 | `ip link set eth1 up` | Switch the interface on. |
| 2 | `dhcptool eth1` | Ask the camera for an address. |
| 3 | `ip route del default dev eth1` | `dhcptool` also makes the camera the hub's **default route**: where traffic for the whole internet goes. The camera isn't the internet, so we remove that. |

And for every camera, one more:

| Step | Linux command | What it does |
|---|---|---|
| 4 | `ip rule add to 172.29.1.0/24 lookup main prio 9000` | A **routing rule**. See below. |

### Why the routing rule is needed

Android doesn't let ordinary apps send network traffic wherever they like. Each app can only use
the networks that Android itself set up for it. Because Android didn't set up `eth1`, the Robot
Controller app isn't allowed to use it, even once it's switched on.

Android decides this using **routing rules**: a numbered list of "if the traffic looks like this,
use that routing table". The rule in step 4 says: *traffic going to 172.29.1.anything may use the
main routing table*. The main routing table is where Linux put the route to the camera when the
interface was switched on. With the rule in place, the Robot Controller app's requests reach the
camera.

The `prio 9000` is the rule's position in the list. We also use it to find our own rules again.

### Getting permission to run these commands

There's a catch. Changing network settings needs **administrator** rights ("root"), and the
Robot Controller app is an ordinary app without them.

But the Control Hub has a service called **adb** (Android Debug Bridge) running on network port
5555. It's how Android Studio deploys your code over Wi-Fi. adb can open a **shell** (a command
line) on the hub, and on the Control Hub that shell is allowed to use the `su` command to run
commands as the administrator.

So the code connects to adb **on the same Control Hub it's running on** (address `127.0.0.1`
always means "this device"), and asks it to run the commands above, using `su` for the ones that
need administrator rights. `AdbShell.java` does this. It speaks adb's simple message format
directly, so no extra library is needed.

### Not fighting Android

The code is careful to leave Android in charge of its own interface:

- It only switches on interfaces that are **off**. It never touches one that is already on.
- It only does it once Android has **already switched on a different interface**. That means
  Android has made its choice, and won't try to take this one too.
- It waits until an interface has been off for **3 seconds** before touching it, so Android
  always gets the first chance (for example, just after the robot powers up).
- It remembers which interfaces **it** switched on, so it never mistakes Android's for its own.

## Part 3: keeping it working

### The background check

A thread (a piece of code that runs alongside everything else) starts when the Robot Controller
app starts. Every 3 seconds it:

1. **Reads the current state.** One quick command lists each `eth` interface, whether it is
   switched on, its address, and our routing rules. This needs no administrator rights and
   changes nothing.
2. **Forgets interfaces that have disappeared.** When a camera is unplugged or loses power, its
   interface disappears. If it comes back, it gets a fresh start.
3. **Switches on any interface that needs it** (steps 1 to 3 above). If one of ours is on but
   has no address (the camera wasn't ready yet), it asks again.
4. **Adds any missing routing rule** (step 4).
5. **Updates the status line** that you see in telemetry.

Most of the time, steps 3 and 4 have nothing to do, and the check takes a few milliseconds. The
thread runs at the lowest priority, so it never slows down your OpMode.

### Why it starts on its own

The FTC SDK has an annotation, `@OnCreateEventLoop`, that tells it to run a method when the
Robot Controller app starts. `MultiLimelight` uses it to start the background check. This means
the second camera is ready before you even choose an OpMode, and that the robot configuration
**Scan** can find it.

### Why every step is safe to repeat

On real hardware we found that, occasionally, a command runs but its reply never arrives. So
every step is written to be safe to run again:

- Switching on an interface that is already on does nothing.
- If DHCP fails, the next check asks again.
- The code only adds a routing rule if it doesn't see one already.
- An interface is marked as "ours" **before** the code switches it on, so if the reply goes
  missing, it's still treated as ours next time.

If a step fails, the next check, 3 seconds later, finishes the job.

### Why nothing is permanent

All of these changes live in the Control Hub's memory, not in its storage. Nothing is written to
a file, and no setting is saved. When the Control Hub turns off, everything is forgotten, and it
starts up exactly as it came from REV. That is also why the code has to run every time the robot
starts.

## Part 4: the files

| File | Contents |
|---|---|
| `MultiLimelight.java` | The background check (Part 3), the decisions about when to switch an interface on (Part 2), the two commands that change things, and the methods your OpMode calls. |
| `NetworkState.java` | The command that reads the current state, and the code that turns its output into a list of interfaces. |
| `AdbShell.java` | The adb client: connects to `127.0.0.1:5555`, sends a command, returns its output. |
| `MultiLimelightExample.java` | An example TeleOp. |

## Seeing what it's doing

Everything the code does is written to the robot log under the tag `MultiLimelight`, but only
when something changes, so the log stays short. With your laptop connected to the Control Hub:

```
adb logcat -d -s MultiLimelight
```

A normal start-up looks like this:

```
I MultiLimelight: starting, version 1.0
I MultiLimelight: network: eth0 off; eth1 off | rules for []
I MultiLimelight: network: eth0 172.29.0.20/24 (Android); eth1 off | rules for []
I MultiLimelight: eth1 is off; giving Android 3000 ms to take it first
I MultiLimelight: switching on eth1
I MultiLimelight: eth1 switched on. dhcptool said: ...
I MultiLimelight: adding routing rule for 172.29.0.0/24 (eth0)
I MultiLimelight: adding routing rule for 172.29.1.0/24 (eth1)
I MultiLimelight: status: eth0 172.29.0.20/24 (Android); eth1 172.29.1.20/24 (set up by us)
```

The same lines are saved in the Control Hub's robot log files, which you can download from the
Robot Controller's web page.
