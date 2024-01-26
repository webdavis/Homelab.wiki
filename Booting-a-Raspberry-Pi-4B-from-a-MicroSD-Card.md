In this document I go over installing Raspberry Pi OS (64-bit) Lite on Raspberry Pi 4B.
This process should work for any Raspberry Pi compatible OS.

## Download the OS image

Go to [Raspberry Pi OS downloads page](https://www.raspberrypi.org/downloads/raspberry-pi-os/),
right click the **Raspberry Pi OS (64-bit)** link and select `Copy Link Address`.

Alternatively, download the compressed file with `curl` from the command-line, like so:

```bash
curl -L 'https://downloads.raspberrypi.org/raspios_lite_arm64/images/raspios_lite_arm64-2023-12-11/2023-12-11-raspios-bookworm-arm64-lite.img.xz' --output raspios.img.xz
```

`wget` is another option:

```bash
wget 'https://downloads.raspberrypi.org/raspios_lite_arm64/images/raspios_lite_arm64-2023-12-11/2023-12-11-raspios-bookworm-arm64-lite.img.xz' -O raspios.img.xz
```

## Extract the IMG file

Install the `unxz` package if you don't have it. Debian systems ship with this tools as part of
the `xz-utils` package. However, if you are on Mac OS it's available through Homebrew:

```bash
brew install xz
```

You can then uncompress the image using `unxz`, like so:

```bash
unxz raspios.img.xz
```

## Connecting a MicroSD Card

In order to flash the OS image to a MicroSD card, you need to connect the MicroSD card to your
computer somehow. Honestly, it's becoming increasingly unlikely that your computer will have a
MicroSD card port, or even an SD Card port to accomplish this, so I recommend picking up an SD
Card Reader to future proof your installations. This [UGREEN SD Card
Reader](https://www.amazon.com/UGREEN-Reader-Memory-Windows-Simultaneously/dp/B01EFPX9XA/)
works pretty well.

Insert the MicroSD card into the MicroSD card Port and plug the reader into your dev machine.

## Unmounting the MicroSD Card to Prevent Filesystem Corruption

Since this guide uses `dd` to copy the OS image to the MicroSD Card, the filesystem on the
MicroSD Card needs to be unmounted prior to copying the OS image to it.  This is because `dd`
writes raw bytes to the filesystem. If the kernel decides to access the filesystem on your
MicroSD Card while you are writing to it, then your image may become corrupted. If you're
_lucky_, then the image won't boot when you plug it into your Pi. If you are _unlucky_ then it
will boot, and you will have strange problems down the road.

### Unmounting on Linux

Use the `lsblk` tool to list the block devices attached to your computer. You should see
the MicroSD Card listed:

```bash
lsblk -fs
```

```
mmcblk0p1        vfat       boot   4AD7-B4D5
└─mmcblk0
mmcblk0p2        ext4       rootfs 2887d26c-6ae7-449d-9701-c5a4018755b0
└─mmcblk0
```

Some Linux distros automatically install auto-mounting software that will mount your boot
device as soon as it's recognized by `udev`. If that's the case for your OS then you will need
to manually unmount the MicroSD Card partitions, like so:

```bash
udisksctl unmount -b /dev/mmcblk0p1
```

```
# Output
Unmounted /dev/mmcblk0p1.
```

```bash
udisksctl unmount -b /dev/mmcblk0p2
```

```
# Output
Unmounted /dev/mmcblk0p2.
```

> [!TIP]
> In fact, just to be safe, it's good to be paranoid and run this command regardless.

### Unmounting on Mac OS X

If you have the defaults set, then Mac OS X will automatically mount the MicroSD Card. Run
the following command to locate the disk label that the macOS kernel assigned the boot
device:

```bash
diskutil list
```

```
# Output
/dev/disk6 (external, physical):
   #:                       TYPE NAME                  SIZE       IDENTIFIER
   0:     Apple_partition_scheme                      *63.7 GB    disk6
   1:        Apple_partition_map                       4.1 KB     disk6s1
   2:                  Apple_HFS                       4.1 MB     disk6s2
```

Then unmount it from the system, like so:

```bash
diskutil unmountDisk /dev/disk6
```

```
# Output
Unmount of all volumes on disk6 was successful
```

## Flash the Image using dd

`dd` comes installed by default on both Linux and Mac OS X.

Use `dd` to copy the image to the MicroSD Card. Note that it may take `dd` a while to finish,
depending on how big the image is.

```bash
sudo dd if=raspios.img of=/dev/disk6
```

Once `dd` finishes copying the image to the USB Drive, make sure your OS didn't remount the
device. If it did then just unmount it one more time.

## Optionally use pv to view the progress of dd

You can use `pv` to view the progress of `dd` while its flashing the image to the MicroSD
Card.

#### Installing pv on Linux using apt-get

```bash
sudo apt-get install -y pv
```

#### Installing pv on Mac OS X using Homebrew

```bash
brew install pv
```

#### Flash the image

Use `pv` to view the progress of the copy, like so:

```bash
pv raspios_full_armhf_latest.img | sudo dd of=/dev/mmcblk0
```

## Booting

Now disconnect the MicroSD Card from your computer, plug it into your Raspberry Pi's
MicroSD Card slot and connect a power supply to your Pi. It should boot right up.

If it doesn't boot successfully then go back and recopy the OS image to your MicroSD Card,
making sure that the device filesystem is unmounted prior to doing so.
