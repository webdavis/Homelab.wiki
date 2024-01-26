# Raspberry Pi OS Pre-Boot Configuration

This page documents my base configuration for a dev board running Raspberry Pi OS. I view
the steps taken here as a default configuration for my Pi's.

> [!IMPORTANT]
> **Before You Begin:** This guide assumes you have already loaded Raspberry Pi OS on a MicroSD
> card, or some other secondary-memory device. If you don't have an installation medium with
> Raspberry Pi OS flashed to it, then I recommend following the steps in [Booting a Raspberry
> Pi from a MicroSD Card](Booting-a-Raspberry-Pi-4B-from-a-MicroSD-Card) to set one up, prior
> to following this guide.
> 
> All of the configuration in this guide was done on Raspberry Pi OS Lite 64-bit, but these
> steps should work for Raspberry Pi OS 32-bit and any Debian-based Raspberry Pi OS version.

- [Mounting the Boot Partition](#mounting-the-boot-partition)
	- [On Linux](#on-linux)
	- [On Mac OS](#on-mac-os)
- [Connecting To The WLAN At Boot](#connecting-to-the-wlan-at-boot)
	- [The Problem](#the-problem)
	- [Investigation](#investigation)
		- ["No, you can't! There must be another way!"](#no-you-cant-there-must-be-another-way)
	- [The Fix](#the-fix)
	- [DEBUG: What if your Pi still doesn't connect to WiFi?](#debug-what-if-your-pi-still-doesnt-connect-to-wifi)
- [Enabling SSH](#enabling-ssh)
- [Setting a Static IP Address](#setting-a-static-ip-address)
- [Enabling The Serial Console](#enabling-the-serial-console)
	- [If bluetooth access IS needed](#if-bluetooth-access-is-needed)
	- [If bluetooth access IS NOT needed](#if-bluetooth-access-is-not-needed)
- [Time to Boot](#time-to-boot)

## Mounting the Boot Partition

The instructions in this section should be performed prior to booting Raspberry Pi OS on your
Raspberry Pi. What I mean is that _your MicroSD Card (or whatever installation medium you are
using) should be plugged into your development computer with Raspberry Pi OS flashed to it._

From there, the Raspberry Pi OS `boot` partition needs to be mounted on your development
computer. The following sections explain how to do this from a Linux or Mac OS development
computer.

### On Linux

If your development computer is a Linux distribution, you can run the following command to
locate the block device that contains the `boot` partition:

```bash
lsblk -fs
```
<details>
<summary>Example Output</summary>

```
mmcblk0p1        vfat       boot   4AD7-B4D5
└─mmcblk0
mmcblk0p2        ext4       rootfs 2887d26c-6ae7-449d-9701-c5a4018755b0
└─mmcblk0
```
</details>

Now mount the `boot` partition, like so:

```bash
udisksctl mount -b /dev/mmcblk0p1
```
<details>
<summary>Example Output</summary>

```
Mounted /dev/mmcblk0p1 at /media/user/boot
```
</details>

The partition should be mounted somewhere on your root filesystem. Mine mounted at
`/media/user/boot`.

### On Mac OS

If you're on Mac OS then you can list the available disks and volumes devices by running the
following command:

```bash
diskutil list
```
<details>
<summary>Example Output</summary>

```
/dev/disk6 (external, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *32.0 GB    disk6
   1:             Windows_FAT_32 bootfs                  536.9 MB   disk6s1
   2:                      Linux                         2.2 GB     disk6s2
                    (free space)                         29.3 GB    -
```
</details>

Then you mount the device using it's full path, like so:

```bash
diskutil mountDisk /dev/disk6
```
<details>
<summary>Example Output</summary>

```
Volume(s) mounted successfully
```
</details>

## Connecting To The WLAN At Boot

In certain situations you may want your Pi to be WiFi ready.

### The Problem

By default, the `wlan0` interface is DOWN on a fresh Raspberry Pi OS installation. You may
think that it would be as simple as turning the `wlan0` interface on, but that's not the
case with wireless capable RPi's!

If you were to try and turn the `wlan0` (of WiFi) interace on from your Raspberry Pi you would
get the following error:

```bash
sudo ip link set wlan0 up
```

```
RTNETLINK answers: Operation not possible due to RF-kill
```

### Investigation

This error happens because Raspberry Pi OS has a safety feature in which it prevents the use of
WiFi until you set your country of residence. This is due to different countries having
different regulations around wireless communication protocols.

To enable WiFi functionality, you need to configure your Raspberry Pi with your country code.
This can be done through the Raspberry Pi Configuration tool, or `raspi-config`, using the
following steps:
    
1. Open the `raspi-config` tool from your terminal command line by typing `sudo raspi-config`.
2. Navigate to `Localisation Options`.
3. Choose `Change WLAN Country`.
4. Then, set your wireless LAN country based on your current location.

Once you set the WLAN Country Code, the Raspberry Pi OS boot scripts issue an `rfkill` command
to unblock the wireless card when the Pi boots. That `rfkill` command alters the flags in the
`/var/lib/systemd/rfkill` directory.

#### "No, you can't! There must be another way!"

However, there's is another way to fix this that it more *automation friendly*. There is a
Systemd service `/lib/systemd/system/raspberrypi-net-mods.service` which has the following
contents:

```ini
[Unit]
Description=Copy user wpa_supplicant.conf
ConditionPathExists=/boot/wpa_supplicant.conf
Before=dhcpcd.service
After=systemd-rfkill.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/bin/mv /boot/wpa_supplicant.conf /etc/wpa_supplicant/wpa_supplicant.conf
ExecStartPost=/bin/chmod 600 /etc/wpa_supplicant/wpa_supplicant.conf
ExecStartPost=/usr/sbin/rfkill unblock wifi

[Install]
WantedBy=multi-user.target
```

This service looks for a `/boot/wpa_supplicant.conf` file, copies it to
`/etc/wpa_supplicant/wpa_supplicant.conf`, and then uses `rfkill` to unblock the wireless card.

### The Fix

The solution is straightforward: create a `/boot/wpa_supplicant.conf` file prior to booting the
Pi.

Create and change to a temporary directory where you can do work:

```bash
tmp=$(mktemp -d)
pushd $tmp
```
<details>
<summary>Example Output</summary>

```
/tmp/tmp.9zygfPuoR8 /path/to/original_directory
```
</details>

Then compose a `wpa_passphrase.conf` file, like so:

```bash
cat <<EOF | tee wpa_supplicant.conf
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US
# Configure roaming such that wpa_supplicant scans the network for APs every 30 seconds
# when the WiFi signal is below 70%, and every 3600 seconds otherwise.
bgscan="simple:30:-70:3600"

EOF
```

Next, generate and append an encrypted WPA PSK to the file using `wpa_passphrase`:

```bash
wpa_passphrase 'ssid' 'passphrase' >> wpa_supplicant.conf
```

`wpa_passphrase` stupidly prints the unhashed PSK to STDOUT, so remove it with `sed`:

```bash
sed -i '/#psk/d' wpa_supplicant.conf
```

The contents of the `wpa_supplicant.conf` file should now look like this:
```conf
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US
# Configure roaming such that wpa_supplicant scans the network for APs every 30 seconds
# when the WiFi signal is below 70%, and every 3600 seconds otherwise.
bgscan="simple:30:-70:3600"

network={
	ssid="ssid"
	psk=2b1d17285c5410ed5eabe7151291b9744af3182b0eb8af20cc4edd325928e7a2
}
```

Copy this file to the `/media/user/boot` directory:

```bash
mv wpa_supplicant.conf /media/user/boot/
```

From the `$tmp` directory (that you are currently in), securely erase the

`wpa_supplicant.conf` file.
```bash
shred --random-source=/dev/urandom --iterations=1 -u "wpa_supplicant.conf"
```

Now get out of your temp directory:

```bash
popd
```

### DEBUG: What if your Pi still doesn't connect to WiFi?

From a booted Pi, you can troubleshoot the `wpa_supplicant` daemon by running it in the
foreground with debug enabled, like so:

```bash
wpa_supplicant -c /etc/wpa_supplicant.conf -iwlan0 -d
```

## Enabling SSH

Connection to your Pi via SSH is super convenient.

During the boot process Raspberry Pi OS will execute `/lib/systemd/system/sshswitch.service`,
which has the following contents:

```ini
[Unit]
Description=Turn on SSH if /boot/ssh is present
ConditionPathExistsGlob=/boot/ssh{,.txt}
After=regenerate_ssh_host_keys.service

[Service]
Type=oneshot
ExecStart=/bin/sh -c "systemctl enable --now ssh && rm -f /boot/ssh ; rm -f /boot/ssh.txt"

[Install]
WantedBy=multi-user.target
```

This service starts SSH if a `/boot/ssh` file is present during boot. Therefore, all that's
needed to enable SSH during boot is to create an `ssh` file in the `/boot` directory.

Create it like so:

```bash
touch /media/user/boot/ssh
```

## Setting a Static IP Address

If you are only going to use the Pi on a LAN that you are familiar with, then it may be worth
it to set a static IP address on your router so that you can easily find the Pi on the local
network.

To accomplish this we can modify the configuration of the `/etc/network/interfaces` file.
However, as a just-in-case, make a back up of the file first, like so:

```bash
sudo cp interfaces interfaces.bak
```

Then modify the `interfaces` file to the following configuration:

```conf
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback

##
# This Raspberry Pi has the following network interfaces:
#
# - eth0: The ethernet port directly attached to the PCB.
# - wlan0: The WiFi card soldered onto the PCB.
#
# Run the following command to list the available interfaces of the device:
#
#   $ ls /sys/class/net/
##

# The WiFi connection for WLAN connectivity.
auto wlan0
iface wlan0 inet static
    address [your_static_ip]
    netmask [your_netmask]
    gateway [your_gateway]
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf

# The ethernet connection for LAN connectivity.
auto eth0
iface eth0 inet static
    address [your_static_ip]
    netmask [your_netmask]
    gateway [your_gateway]

```

Replace `[your_static_ip]`, `[your_netmask]`, and `[your_gateway]` with your actual network
details:

- `address`: The static IP you want to assign to your Pi.
- `netmask`: The network mask (usually something like `255.255.255.0`).
- `gateway`: The IP address of your router.

> [!CAUTION]
> It's important to set the **gateway** for each interface to your router's private LAN IP
> address. This ensures that the Raspberry Pi can communicate with other devices on your
> network and access the internet (if needed).

## Enabling The Serial Console

For those times that you don't have an internet connection, nor access to a monitor with an
HDMI cable, it's helpful to be able to connect to your Pi using a serial console.

Pi's can be configured to host a serial console on one of their UARTs. You can then connect to
the serial console by interfacing with which ever GPIO pins the UART is present on.

But your options for setting up serial console access depends on what Raspberry Pi model you
are using.

> [!TIP]
> **Extra Reading:** Before going any further you may want to consult the Raspberry Pi [UART
> configuration](https://www.raspberrypi.org/documentation/configuration/uart.md) page, and
> also read through the `/boot/overlays/README`, to find out what is the best method for your
> Pi.

The Raspberry Pi models: - 3, 4, and Zero W use the mini UART as their primary UART, and PL011
as their secondary UART. You can configure these models to use either of these UARTs, and which
one you should pick depends on your use case. For the Raspberry Pi 4B you have even more UARTs
to choose from, and picking the right one can be difficult. This [Stack Exchange
answer](https://raspberrypi.stackexchange.com/a/107780) is helpful for deciding which one to
use.

I usually pick which UART I want to use by answering the following question. **"Do I need
access to bluetooth or not?**

### If bluetooth access IS needed

Then we the following line in the `media/user/boot/config.txt` file.

```text
enable_uart=1
```

This enables the access to a serial console using the mini UART on GPIO pins 14 (Tx) and 15
(Rx). The mini UART comes with [reduced functionality](), but is generally fine for a serial
console connection.

### If bluetooth access IS NOT needed

Then, we put the following lines in the `media/user/boot/config.txt` file:

```text
enable_uart=1
btoverlay=disable-bt
```

Then, once we have booted into the Raspberry pi for the first time, we must run the following
command to instruct Raspberry Pi OS to not configure the Bluetooth Modems:

```bash
sudo systemctl disable hciuart
```
<details>
<summary>Explanation</summary>

1. **Bluetooth Service Management:** The `hciuart` service in Raspberry Pi OS is responsible
   for initializing the Bluetooth modem and setting up Bluetooth communication. This service is
   configured to use the UART interface for Bluetooth communication.
2. **Reassigning UART:** When you disable the Bluetooth module with `dtoverlay=disable-bt`,
   you're essentially freeing up the primary UART (PL011) that was previously dedicated to
   Bluetooth. This UART can then be used for other purposes, such as serial communication over
   the GPIO pins.
3. **Preventing Conflicts:** If the `hciuart` service is left enabled, it might still attempt
   to interact with the UART interface, expecting to manage a Bluetooth module that is no
   longer active. This can lead to conflicts or errors, as the service may try to initialize or
   communicate with a non-existent Bluetooth module.
4. **Optimizing System Resources:** Disabling the `hciuart` service with `sudo systemctl
   disable hciuart` ensures that the system doesn’t waste resources trying to initialize and
   manage Bluetooth functionality that has been disabled. This makes the system configuration
   cleaner and can prevent potential issues during boot or operation.
5. **Ensuring Stability and Performance:** By disabling the `hciuart` service, you help ensure
   that the UART interface is solely available for the purposes you intend (like serial
   communication) without interference from the Bluetooth initialization process. This can
   improve the stability and performance of whatever application you're using the UART for.
</details>

Then reboot for the changes to take effect:

```bash
sudo systemctl reboot
```

This will switch the **PL011 UART** from the bluetooth controller to **GPIO pins 14 (Tx)** and
**15 (Rx)**, which disables bluetooth on the board. `enable_uart=1` is required regarless in
order to switch on the serial console. If you don't need bluetooth then it's not a big deal and
you get a more efficient UART with PL011.

## Time to Boot

Unmount the boot partition:

```bash
udisksctl unmount -b /dev/mmcblk0p1
```
<details>
<summary>Example Output</summary>

```
Unmounted /dev/mmcblk0p1.
```
</details>

Insert your installation medium (e.g. a MicroSD card) containing Raspberry Pi OS into the Pi
and power it on.

> [!TIP]
> This is the end of the pre-boot configuration section of this guide. The remaining steps in
> this guide assume that the Pi is booted and that you are *logged into it*. To continue go to
> [Raspberry Pi OS Post-Boot Configuration](Raspberry-Pi-OS-Post-Boot-Configuration).
