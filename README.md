## Raspberry Pi setup (Ubuntu 24.04, arm64)

These steps install the EMUC-B202 driver and daemon on a new Raspberry Pi.

NOTE: The driver source is patched for kernel 6.6 and later. It does not compile on older kernels.

NOTE: Innodisk supplies the EMUC library (`lib_emuc2_64.a`) for x86-64 only. The daemon runs on the Pi under qemu.

### A. Install the packages

1. Connect the Pi to the internet.
2. Type `sudo apt update`.
3. Type this command:

   ```bash
   sudo apt install git build-essential can-utils linux-headers-$(uname -r) \
     gcc-x86-64-linux-gnu libc6-dev-amd64-cross qemu-user-static
   ```

### B. Get the source

1. Type `cd ~`.
2. Type `git clone https://github.com/<your-org>/emuccan-b202.git`.
3. Type `cd ~/emuccan-b202`.

### C. Build and install the driver

1. Type `cd ~/emuccan-b202/driver`.
2. Type `make`.
3. Make sure that the file `emuc2socketcan.ko` is in the directory.

   NOTE: The warning "the compiler differs from the one used to build the kernel" is normal. Ignore it.

4. Type `sudo mkdir -p /lib/modules/$(uname -r)/extra`.
5. Type `sudo cp emuc2socketcan.ko /lib/modules/$(uname -r)/extra/`.
6. Type `sudo depmod -a`.

   CAUTION: The driver is specific to one kernel version. After a kernel update, do Step C again.

### D. Block the ELM327 driver

The `can327` driver uses the same line discipline number as the EMUC driver. If `can327` loads, the B202 does not operate.

1. Type `echo "blacklist can327" | sudo tee /etc/modprobe.d/blacklist-can327.conf`.
2. Type `sudo rmmod can327`.

   NOTE: If the message "Module can327 is not currently loaded" shows, ignore it.

### E. Build the daemon

1. Type `cd ~/emuccan-b202/utility`.
2. Type `make CC=x86_64-linux-gnu-gcc`.
3. Type `file emucd_64`.
4. Make sure that the output shows `x86-64`.

   CAUTION: Do not type `make` in the top directory. The daemon step fails with the native compiler.

### F. Connect the hardware

WARNING: Remove electrical power before you install the mini-PCIe card.

1. Install the EMUC-B202 in the mini-PCIe slot.
2. Install a termination jumper on each B202 channel that is at the end of the bus.
3. Connect the CAN cable. Connect CAN-H, CAN-L and GND.
4. Measure the resistance from CAN-H to CAN-L. Make sure that it is 60 Ω.
5. Apply electrical power to the Pi.
6. Type `lsusb | grep 04d8:0205`.
7. Make sure that the output shows `innodisk USB Dual CAN`.

### G. Start the CAN interfaces

Do these steps after each restart.

1. Type `sudo modprobe emuc2socketcan`.

   CAUTION: Load the driver before you start the daemon. If you do not, the wrong driver attaches.

2. Type `ls /dev/ttyACM*`. Record the device name.
3. Type `cd ~/emuccan-b202/utility`.
4. Type this command. Use the device name from Step 2:

   ```bash
   sudo qemu-x86_64-static -L /usr/x86_64-linux-gnu ./emucd_64 -F -s6 /dev/ttyACM0
   ```

5. Make sure that the output shows `netdevice emuccan0`, `netdevice emuccan1` and `EMUC-B202 SocketCAN utility ON`.

   NOTE: The message `ioctl INNO_XMIT_DELAY_CMD: Inappropriate ioctl for device` is normal. Ignore it.

   NOTE: If the message `EMUCSetBaudRate() failed!` shows, wait 5 seconds. Do Step 4 again.

   CAUTION: If the output shows `netdevice can0`, the wrong driver is attached. Stop the daemon. Do Step D again. Then do Step G again.

   CAUTION: Do not close this terminal. If the daemon stops, the interfaces stop.

6. Open a second terminal.
7. Type `sudo ip link set emuccan0 up`.
8. Type `sudo ip link set emuccan1 up`.

### H. Set the bit rate

The daemon sets the bit rate. The command `ip link set ... bitrate` does not operate on this card.

| Option | Bit rate |
|--------|----------|
| `-s6`  | 250 kbit/s on both channels |
| `-s45` | 100 kbit/s on channel 1, 125 kbit/s on channel 2 |

1. Type `./emucd_64 -h` to see all options. Run it with `qemu-x86_64-static -L /usr/x86_64-linux-gnu`.
2. Use the option that agrees with the bit rate of your bus.

### I. Test the interfaces

1. Type `candump emuccan0`.
2. Open a third terminal.
3. Type `cansend emuccan0 123#DEADBEEF`.
4. Make sure that a different node on the bus receives the frame.
5. Type `ip -s link show emuccan0`.
6. Make sure that the TX packet count increases.

   NOTE: If the TX packet count stays at 1, no node acknowledges the frame. Examine the wiring, the termination and the bit rate.

### Troubleshooting

| Symptom | Cause | Action |
|---------|-------|--------|
| `insmod: Unknown symbol in module` | `can-dev` is not loaded | Type `sudo modprobe emuc2socketcan`. Do not use `insmod`. |
| Only `can0` shows, not `emuccan0` | `can327` is attached | Do Step D. Then do Step G again. |
| `Could not open '/lib64/ld-linux-x86-64.so.2'` | The `-L` option is missing | Add `-L /usr/x86_64-linux-gnu` to the qemu command. |
| `cansend` gives `No buffer space available` | Frames are not acknowledged | Examine the wiring, the termination and the bit rate. Restart the daemon. |

# EMUC-B202 SocketCAN Driver and Uspace Tool

## Build Driver and Util

Please install kernel development packages on your machine and simply
type 'make' command in root folder of this packge.

There should be two output files:
- src/emuccan.ko : kernel driver of emuc socket can
- src/emucd      : user-space tool for enable emuc socket can

## Usage and Example

Here is a example to use emuccan socket CAN.
```
root@host# insmod emuccan.ko
root@host# emucd -s6 ttyACM0 can0 can1
root@host# ip link set can0 up
root@host# ip link set can1 up
root@host# cansend can0 5A1#11.22.33.44.55.66.77.88
root@host# candump can1
```

The detail usage of 'cansend' and 'candump', please refer the open source
project 'can-utils' (https://github.com/linux-can/can-utils).

You can specified the CAN speed for two channels when execute 'emucd'
daemon, type 'emucd -h' for help.

```
root@host# emucd -s6 /dev/ttyACM0  (250 KBPS on both channel)
root@host# emucd -s45 /dev/ttyACM0 (100 KBPS on ch1, 125 KBPS on ch2)
```

## Troubleshooting

If the can device did not show up after 'emucd' is executed. Please check
your system log to see if there is any error message reported by emuccan
or emucd.

```
root@host# tail -n 100 /var/log/syslog (Ubuntu)
root@host# tail -n 100 /var/log/message (CentOS)
```

Or, you can try to run 'emucd' in foreground to see if there is any error
reported.

```
root@host# emucd -F -s6 /dev/ttyACM0
```

There cannot be two EMUCD daemon running with same TTY device. You must
kill the previous one before running a new one on same device.

## A note on device names

Unfortunately, emucd_64 is hardcoded(!) to only accept certain device names
defined in an extern variable called comports (search inside
lib_emuc2_64.a object). Yup. Go figure. So we hardcode it to `/dev/ttyCAN0`
for now. Even worse, we used to use /dev/ttyACM9 but that was causing issues
with un-plugging and replugging enough tty devices that our symlink was
interferring with the dynamic kernel defined names (on the 10th replug).

## Debian and System Install

This version of the library also includes a debianization which will build
a package and install it on Ubuntu systems.

To build the library and create the repo use:

* `make clean`
* Bionic-Melodic:
  * `export KERNEL_VER=$(uname -r)` # 5.3.7nlb
* Focal-Noetic (Stock Kernel)
  * `apt install linux-headers-5.4.0-96-generic` # This can change depending on which kernel you want to build
  * `export KERNEL_VER=$(uname -r)` #stock kernel
  * `export VER_SUFFIX=greenzie` #OPTIONAL if you want to brand version
* `export KERNEL_SRC=/usr/src/linux-headers-${KERNEL_VER}/`
* `make`

This will generate two files, `emucd_64` (a userspace binary) and
`emuc2socketcan.ko` (a kernel module). The latter needs be rebuilt for each
kernel (even new configurations of the same kernel version), but the former
should be reusable.

To build the debian package, run:

* `mkdir build`
* `cd build`
* `cmake ..`
* `make`
* `cpack`

You should now have a debian called emuccan-b202_2.7.1-1.deb.

The trailing -1 is a version you can bump inside CMakeLists.txt when
rebuilding the same source for a new kernel version.
