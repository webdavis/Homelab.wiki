# Raspberry Pi OS Post-Boot Configuration

>[!IMPORTANT]
> This guide assumes you have followed the instructions in [Raspberry Pi OS Pre-Boot
> Configuration](Raspberry-Pi-OS-Pre-Boot-Configuration). If you haven't then I recommend
> following the steps there, prior to following this guide.

- [Login](#login)
- [Changing The Default User Account](#changing-the-default-user-account)
  - [Enable the Root Account](#enable-the-root-account)
  - [Rename the Default User Account](#rename-the-default-user-account)
  - [Change the Default Password](#change-the-default-password)
- [Securing The SSH Connection](#securing-the-ssh-connection)
  - [Copy over your SSH Public Key](#copy-over-your-ssh-public-key)
  - [Configure SSH Server](#configure-ssh-server)
  - [Create the sshusers group](#create-the-sshusers-group)
- [Authorizing the User for No Password sudo Access](#authorizing-the-user-for-no-password-sudo-access)
- [Setting The Hostname](#setting-the-hostname)
- [Installing The Latest Upgrades](#installing-the-latest-upgrades)
  - [Ensure that the firmware is up to date](#ensure-that-the-firmware-is-up-to-date)
  - [Verify the firmware is up to date](#verify-the-firmware-is-up-to-date)
- [Installing Basic Tooling](#installing-basic-tooling)
- [Configuring UFW firewall](#configuring-ufw-firewall)
  - [Reverting to the defaults](#reverting-to-the-defaults)
  - [Allow SSH Connections](#allow-ssh-connections)
  - [Fix the UFW and iptables-persistent conflict](#fix-the-ufw-and-iptables-persistent-conflict)
  - [Configure Logging](#configure-logging)
  - [Enable UFW](#enable-ufw)
    - [Check its Status](#check-its-status)
- [Installing SSH Security Modules](#installing-ssh-security-modules)
  - [Why use Fail2Ban if you are using password-less login?](#why-use-fail2ban-if-you-are-using-password-less-login)
  - [Configure an Email Client for Fail2Ban](#configure-an-email-client-for-fail2ban)
    - [Setup msmtp](#setup-msmtp)
  - [Configuring Fail2Ban](#configuring-fail2ban)
- [Configuring System Time](#configuring-system-time)
  - [Set the locale](#set-the-locale)
  - [Change the Timezone](#change-the-timezone)
  - [Install NTP](#install-ntp)
- [Configuring Auto Upgrades](#configuring-auto-upgrades)
- [Installing Ansible Dependencies](#installing-ansible-dependencies)
- [Configuring GitHub Authentication](#configuring-github-authentication)
  - [gitconfig](#gitconfig)
  - [GitHub SSH Connection](#github-ssh-connection)
  - [Automatically Start ssh-agent](#automatically-start-ssh-agent)
  - [Can you authenticate to GitHub?](#can-you-authenticate-to-github)
- [Clean Up](#clean-up)

## Login

Remember that we enabled SSH, so you can log into Raspberry Pi OS using SSH. However, in order
to do this, you need to know the IP address of the Pi interface on your LAN. You can either
find the IP by logging into your router, or if you set a static IP then you can use whatever
you set it to. I'll assume you set a static IP.

From another machine on your LAN, run the following command to login using SSH:

```bash
ssh pi@10.0.0.143
```

## Changing The Default User Account

Raspberry Pi OS comes with the default user account `pi`, with the password `raspberry`. For
security reasons it's a good idea to change these.

Begin by first logging in to Raspberry Pi OS using the default username and password:

```bash
Raspbian GNU/Linux 10 raspberrypi ttyS0

raspberrypi login: pi
Password:
Last login: Mon Oct 19 22:59:22 BST 2020 on ttyS0
Linux raspberrypi 5.4.51-v7l+ #1333 SMP Mon Aug 10 16:51:40 BST 2020 armv7l

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.

SSH is enabled and the default password for the 'pi' user has not been changed.
This is a security risk - please login as the 'pi' user and type 'passwd' to set a new password.
```

### Enable the Root Account

It's impossible to rename an account that you are currently logged into. So the easiest way to
accomplish renaming the user account is by logging into `root`.

But you can't login to the `root` account until you've enabled it. You can enable it by
assigning it a password, like so:

```bash
sudo passwd root
```

You will be prompted to type and retype your new password:

```
New password: **********
Retype new password: **********
```

Create a secure password for `root` and store it somewhere safe (e.g. your favorite Password
Manager).

Now change to the `root` account using the password you just created:

```bash
sudo su -
```

### Rename the Default User Account

The benefit of renaming the default user account (`pi`), instead of creating a new one and then
deleting `pi`, is that you don't have go reassign the new user account to all of the groups
that the default account was assigned to. In a production setting you may want to manually
assign the user account to groups one at a time and really think about what attack vectors each
presents for the user account. However, for dev boards that I am constantly experimenting with,
it makes sense to stick with the defaults.

Rename the default `pi` account by running the following command:

```bash
usermod -l localuser pi
```

Now change the user's home directory and move all of the contents of the original home
directory to the new users home directory by running this command:

```bash
usermod -m -d /home/localuser localuser
```

Create the user group and add the new user to it.

```bash
groupadd localuser
usermod -g localuser localuser
```

### Change the Default Password

Run the following command to change the new user's account password:

```bash
passwd user
```

Then you'll be prompted to enter the current password, which by default is `raspberry`,
followed by your new password:

```
Changing password for user.
Current password: raspberry
New password: **********
Retype new password: **********
passwd: password updated successfully
```

Now it's time to logout:

```bash
root@raspberry:# logout
user@raspberry:$ logout
Shared connection to 10.0.0.143 closed.
```

## Securing The SSH Connection

It's risky to login over SSH using a password. It's more secure to authenticate using an SSH
key pair. In this section you will be setting up a secure SSH connection.

### Copy over your SSH Public Key

First create the `~/.ssh` directory:

```bash
ssh user@10.0.0.143 mkdir ~/.ssh
```

Run the following command to copy your public key from your machine to the Pi:

```bash
scp ~/.ssh/id_rsa.pub user@10.0.0.143:~/.ssh/
```

Then login to the Pi again:

```bash
ssh user@10.0.0.143
```

### Configure SSH Server

Set the contents of `/etc/ssh/sshd_config` to the following:

```conf
Port 7888
LogLevel VERBOSE
PermitRootLogin no
PasswordAuthentication no
ChallengeResponseAuthentication no
PubkeyAuthentication yes
```

### Create the sshusers group

I find that it's easier to manage who is allowed to connect to my machines using a dedicated
`sshusers` group and the `AllowGroups` option in the `/etc/ssh/sshd_config` file.

First create the group:

```bash
sudo groupadd sshusers
```

Then add your username to this group:

```bash
usermod -a -G sshusers user
```

Append the following option to the end of the `/etc/ssh/sshd_config` file:

```conf
AllowGroups sshusers
```

Restart the SSH service:

```bash
sudo systemctl restart ssh.service
```

This will kick you out of the SSH session.

SSH back into the machine using public-key-authentication:

```bash
ssh -i ~/.ssh/id_rsa user@10.0.0.143
```

## Authorizing the User for No Password sudo Access

Create the file `/etc/sudoers.d/01_sudoers` with the following contents, using the following
command to initiate the edit:

```bash
sudo visudo -f /etc/sudoers.d/01_sudoers
```

Then add the following to the file and save and exit:

```ini
# Set the default editor used by visudo, and do not allow visudo to use EDITOR/VISUAL.
Defaults editor=/usr/bin/rvim, !env_editor

# Allow members of group wheel to execute any command.
%wheel ALL=(ALL) ALL

# Authorize user to have sudo access without requiring a password.
Defaults:user !authenticate

# Replace feedback with humorous insults.
Defaults insults
```

## Setting The Hostname

Change the hostname by modifying the configuration of the `/etc/hosts` file to the following:

```conf
127.0.0.1       localhost
::1             localhost ip6-localhost ip6-loopback
ff02::1         ip6-allnodes
ff02::2         ip6-allrouters

127.0.1.1       newhostname.localdomain newhostname
```

Then run the following command:

```bash
sudo hostnamectl set-hostname newhostname
```

Test the change with the `getent` command:

```bash
getent hosts
```
<details>
<summary>Example Output</summary>

```
127.0.0.1       localhost
127.0.0.1       localhost ip6-localhost ip6-loopback
127.0.1.1       newhostname.localdomain newhostname
```
</details>

## Installing The Latest Upgrades

Update the package repository and install the latest updates for Raspberry Pi OS:

```bash
sudo apt-get update && sudo apt-get upgrade -y
```

### Ensure that the firmware is up to date

Run the following command:

```bash
sudo apt-get update && sudo apt-get full-upgrade -y
```

> [!NOTE]
> If the firmware does need to be updated, then this may take a while...

### Verify the firmware is up to date

To verify that the Pi's firmware is up to date, run the following command:

```bash
sudo rpi-eeprom-update
```

You should get an output similar to the following:

```
BCM2711 detected
Dedicated VL805 EEPROM detected
BOOTLOADER: up-to-date
CURRENT: Thu  3 Sep 12:11:43 UTC 2020 (1599135103)
LATEST: Thu  3 Sep 12:11:43 UTC 2020 (1599135103)
FW DIR: /lib/firmware/raspberrypi/bootloader/critical
VL805: up-to-date
CURRENT: 000138a1
LATEST: 000138a1
```

If the `BOOTLOADER` field says `up-to-date`, and the `CURRENT: 000138a1` and `LATEST: 000138a1`
fields match, then the bootloader is up to date and is the latest version. If your Pi needs to
be updated then the `CURRENT` and `LATEST` fields won't match.

If they don't match then run the following command to update the bootloader:

```bash
sudo rpi-eeprom-update -a
```

## Installing Basic Tooling

There are some basic tools that should be installed on every Pi, regardless of the use case:

```bash
sudo apt-get install -y neovim git build-essential
```

## Configuring UFW firewall

Install UFW:

```bash
sudo apt-get install -y ufw
```

By default UFW will deny all incoming connections, and allow all outgoing connections.

If you plan on using IPv6 addresses on your Pi, then UFW support for IPv6 will have to be
enabled, like so:

```bash
sudo sed -i 's/IPV6=no/IPV6=yes/' /etc/default/ufw
```

UFW will now be configured to write both IPv4 and IPv6 firewall rules.

### Reverting to the defaults

If at any point you want to reset UFW to its defaults, then run the following command:

```bash
sudo ufw reset
```
<details>
<summary>Example Output</summary>

```
Resetting all rules to installed defaults. Proceed with operation (y|n)? y
Backing up 'user.rules' to '/etc/ufw/user.rules.20201015_205956'
Backing up 'before.rules' to '/etc/ufw/before.rules.20201015_205956'
Backing up 'after.rules' to '/etc/ufw/after.rules.20201015_205956'
Backing up 'user6.rules' to '/etc/ufw/user6.rules.20201015_205956'
Backing up 'before6.rules' to '/etc/ufw/before6.rules.20201015_205956'
Backing up 'after6.rules' to '/etc/ufw/after6.rules.20201015_205956'
```
</details>

### Allow SSH Connections

UFW comes with a built in OpenSSH profile.

If you want to change the behavior of the OpenSSH profile, then edit the
`/etc/ufw/applications.d/openssh-server` file prior to enabling it. For example, you can edit
the file so that the OpenSSH profile uses port `7888` instead of the default port `22`, like
so:

```ini
[OpenSSH]
title=Secure shell server, an rshd replacement
description=OpenSSH is a free implementation of the Secure Shell protocol.
ports=7888/tcp
```

Then start the OpenSSH profile:

```bash
sudo ufw allow "OpenSSH"
```

### Fix the UFW and iptables-persistent conflict

Sometimes I deploy Docker containers on my Pi's. Docker uses `iptables-persistent` to manager
the same firewall as UFW. This presents a boot time conflict between the two firewall services.

If Docker is enabled at boot time, then it will start `iptables-persistent`, which will prevent
UFW from starting. To fix this you need to alter the `/lib/systemd/system/ufw.service` file to
instruct UFW to start after `iptables-persistent`.

> [!TIP]
> **But why not just use `iptables-persistent` instead of UFW?**  
> Personally, I think UFW is much easier to use. Also, UFW does a lot of the work for you.
> `iptables-persistent` is powerful, but complex.

Before you change the original service file, you should make a backup of it:

```bash
sudo cp /lib/systemd/system/ufw.service /lib/systemd/system/ufw.service.original
```

Now add the `After=netfilter-persistent.service` option to the
`/lib/systemd/system/ufw.service` file so that the file contents look like the following:

```ini
[Unit]
Description=Uncomplicated firewall
Documentation=man:ufw(8)
DefaultDependencies=no
Before=network.target
After=netfilter-persistent.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/lib/ufw/ufw-init start quiet
ExecStop=/lib/ufw/ufw-init stop

[Install]
WantedBy=multi-user.target
```

### Configure Logging

Turn on logging and set the logging level to `medium`. This makes it easier to figure out
what's going on with the firewall:

```bash
sudo ufw logging medium
```
<details>
<summary>Example Output</summary>

```
Logging enabled
```
</details>

### Enable UFW

```bash
sudo ufw enable
```
<details>
<summary>Example Output</summary>

```
Firewall is active and enabled on system startup
```
</details>

#### Check its Status

Ensure the desired firewall rules are set:

```bash
$ sudo ufw status verbose
Status: active
Logging: on (medium)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
7888/tcp (OpenSSH)         ALLOW IN    Anywhere
7888/tcp (OpenSSH (v6))    ALLOW IN    Anywhere (v6)
```

## Installing SSH Security Modules

Enabling SSH on your device creates a vector of attack and paints your devices as a potential
target on a network.

If you want to test this out just go expose a service over public internet, set a relatively
strong account password, allow incoming SSH connections via port 22 (or whatever you changed
your port to) on your firewall, and then run `tail -f /var/log/auth.log` and you will see
systematic and periodic failed login attempts to your machine. These periodic login attempts
represent brute force attacks by bots and malicious users.

Fail2Ban can stuff this attack vector by automatically banning an attackers network address on
your `iptables` firewall once that attacker has reached a predefined number of failed login
attempts when logging in via a password.

### Why use Fail2Ban if you are using password-less login?

Given the nature of Fail2Ban, that's a reasonable question. Fail2Ban will only jail IPs that
attempt to login using a password. If your server is using password-less login then Fail2Ban
won't be able to jail them. However, good security practice assumes that we humans are prone to
making mistakes. What if I accidentally setup SSH incorrectly, allowing password
authentication? Well then I like to have Fail2Ban running for when I fuck up.

But Fail2Ban also cuts down on system log spam, and will intercept login attempts, preventing
them from spamming the system logs. So I like to run it for that reason, too.

### Configure an Email Client for Fail2Ban

Fail2Ban has the capability of sending emails to notify you of activity on your computer when
one of its jails intercepts traffic. Since this is a dev machine I prefer to use `msmtp`, which
is a send-only SMTP client that can be used to send the emails. `msmtp` is lightweight, and
requires minimal configuration to get it working.

Getting Fail2Ban to interface directly with `msmtp` requires quite a few lines of Bash, so I
don't like that option. Instead, I prefer to configure Fail2Ban to use `sendmail`, and then
configure `msmtp` with a `sendmail` alias.

Install the following packages:

```bash
sudo apt-get install -y sendmail msmtp msmtp-mta
```

The `msmtp-mta` package automatically creates a `sendmail` alias to `msmtp` so that services
that call `sendmail` will subsequently call `msmtp`.

Now all that's left to do is setup `msmtp`.

#### Setup msmtp

Create the `/etc/msmtprc` file with the following contents, replacing the relevant fields with
your email domain's configuration:

```conf
defaults
host mail.example.com
port 587
protocol smtp
auth on
tls on
tls_starttls on
tls_certcheck on
tls_trust_file /etc/ssl/certs/ca-certificates.crt

# Enable logging. (msmtp will append one line to the log file for each account it emails.
logfile /var/log/msmtp.log

account default
from username@example.com
user username
password "<super-secret-password>"

# vim:filetype=msmtp
```

The last thing to do is make sure the `/etc/msmtprc` file is readable and writable, otherwise
`msmstp` will fail:

```bash
sudo chmod 600 /etc/msmtprc
```

### Configuring Fail2Ban

Install Fail2Ban:

```bash
sudo apt-get install -y fail2ban
```

By default, Fail2Ban stores its default configuration in the `/etc/fail2ban/jail.conf` file.
However, the `jail.conf` file is distributed by Fail2Ban, and may by modified by the Fail2Ban
devs during upgrades. This means that you shouldn't alter this file. The `man` page for the
`jail.conf` file (`man jail.conf`) instructs us to add our customizations of Fail2Ban in the
`/etc/fail2ban/jail.local` file.

First, create this file by copying the `jail.conf`, like so:

```bash
sudo cp -a /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```

Then you add the following settings to the `/etc/fail2ban/jail.local` file, instructing
Fail2Ban to notify you via email when suspicious activity pops up:

```conf
[DEFAULT]

bantime  = 15m
findtime  = 30m
maxretry = 3
destemail = username@gmail.com
sender = fail2ban@hostname
mta = sendmail
action = %(action_mwl)s

[sshd]
enabled = true
# Match this port number the one in /etc/ssh/sshd_config.
port = 7888
logpath = /var/log/auth.log
# See issue regarding Debian systems and backend=systemd:
# https://github.com/fail2ban/fail2ban/issues/3292#issuecomment-1142503461
backend=systemd
```

> [!NOTE]
> For more information on `jail.local` settings, see `man jail.conf`.

Finally, restart Fail2Ban:

```bash
sudo systemctl restart fail2ban.service
```

Run the following command to verify it's working correctly:

```bash
sudo systemctl status fail2ban
```

> **Example Output**  
> ```
> ● fail2ban.service - Fail2Ban Service
>      Loaded: loaded (/lib/systemd/system/fail2ban.service; enabled; preset: enabled)
>      Active: active (running) since Sun 2024-01-28 21:45:14 GMT; 2s ago
>        Docs: man:fail2ban(1)
>    Main PID: 10798 (fail2ban-server)
>       Tasks: 5 (limit: 3919)
>         CPU: 373ms
>      CGroup: /system.slice/fail2ban.service
>              └─10798 /usr/bin/python3 /usr/bin/fail2ban-server -xf start
> 
> Jan 28 21:45:14 raspberrypi systemd[1]: Started fail2ban.service - Fail2Ban Service.
> Jan 28 21:45:14 raspberrypi fail2ban-server[10798]: Server ready
> ```

## Configuring System Time

Now it's time to configure the system clock on the Pi.

### Set the locale

Locales are used by `glibc` and other locale-aware programs and libraries for all sorts of
things. In fact, if you don't set the locale, when you go to set the timezone with
`timedatectl`, `timedatectl` will complain.

First you must edit the `/etc/locale.gen` file, commenting out the default locale, and
uncommenting the nearest locale. For example:

```conf
# en_GB.UTF-8 UTF-8
en_US.UTF-8 UTF-8
```

After editing the file, generate the locale, like so:

```bash
sudo locale-gen
```

### Change the Timezone

Run the following command to set your timezone:

```conf
sudo timedatectl set-timezone America/New_York
```

### Install NTP

Many services won't work correctly if their system clocks aren't in sync. NTP will keep the
Pi's system clock in sync with the other servers on my LAN.

```bash
sudo apt-get install -y ntp
```

## Configuring Auto Upgrades

Since the Pi is exposed on the network it should be configured so that the latest regular and
security upgrades are installed automatically.

The `unattended-upgrades` package can take of this for you; however, in order for it to notify
you of errors using email, the `mailx` command must be available on the system. The `bsd-xmail`
package provides this command, and the `msmtp-mta` package already provides an alias to `msmtp`
for `mailx`, so it should work out the gate.

Install `bsd-xmail` and `unattended-upgrades`:

```bash
sudo apt-get install -y bsd-xmail unattended-upgrades
```

This will create the files `50unattended-upgrades` and `20auto-upgrades` in the
`/etc/apt/apt.conf.d/` directory. Since you will be modifying them, first create backups of the
original files:

```bash
$ cd /etc/apt/apt.conf.d/
$ sudo cp -a 50unattended-upgrades ../50unattended-upgrades.original
$ sudo cp -a 20auto-upgrades ../20auto-upgrades.original
```

> [!NOTE]
> We put the original files in the parent directory so that apt doesn't complain about them.

Then edit the `/etc/apt/apt.conf.d/50unattended-upgrades` file so that it has the following
contents:

```conf
Unattended-Upgrade::Origins-Pattern {
  "origin=Debian,codename=${distro_codename}-updates";
  "origin=Debian,codename=${distro_codename},label=Debian";
  "origin=Debian,codename=${distro_codename},label=Debian-Security";
};

Unattended-Upgrade::Package-Blacklist {
  //"linux-";

  // Use $ to explicitly define the end of a package name. Without the $, "libc6" would
  // match all of them.
  //"libc6$";
  //"libc6-dev$";
  //"libc6-i686$";

  // The following matches packages like xen-system-amd64, xen-utils-4.1,
  // xenstore-utils and libxenstore3.0
  //"(lib)?xen(store)?";
};

Unattended-Upgrade::Mail "user@gmail.com";
Unattended-Upgrade::MailOnlyOnError "true";
Unattended-Upgrade::Remove-Unused-Dependencies "false";
Unattended-Upgrade::Verbose "false";
```

Then edit the `/etc/apt/apt.conf.d/20auto-upgrades` file:

```conf
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
APT::Periodic::AutocleanInterval "7";
```

Ensure that each file has the correct permissions:

```bash
sudo chmod 644 20auto-upgrades 50unattended-upgrades
```

Install the `apt-listchanges` package. `apt-listchanges` is a package change history
notification tool which can be configured to send you emails when an update goes wrong:

```bash
sudo apt-get install -y apt-listchanges
```

Assuming you are still in the `/etc/apt/apt.conf.d` directory, change into its parent directory
and create a backup of the `/etc/apt/listchanges.conf` file:

```bash
cd .. && sudo cp -a listchanges.conf listchanges.conf.original
```

Then edit `listchanges.conf` so that it has the following contents:

```conf
[apt]
frontend=pager
which=both
email_address=user@gmail.com
email_format=html
confirm=false
headers=true
reverse=false
save_seen=/var/lib/apt/listchanges.db
```

## Installing Ansible Dependencies

Ansible's `become_user` feature requires the `setfactl` command which is provided by the `acl`
utilities package:

```bash
sudo apt-get install -y acl
```

## Configuring GitHub Authentication

I like to be able to manage my GitHub projects from my Pi at times.

### gitconfig

I will usually copy over the `~/.gitconfig` file from my main dev machine using `scp`, like so:

```bash
scp ~/.gitconfig user@10.0.0.20:~/.gitconfig
```

My `~/.gitconfig` usually has the following contents:

```gitconfig
[user]
	name = Frederick P. Brooks
	email = user@example.com

[core]
	editor = nvim
	autocrlf = input
	excludesfile = ~/.gitignore_global
        pager = less -eFRX

        # Treat spaces before tabs and all kinds of trailing whitespace as an error
	# [default] trailing-space: looks for spaces at the end of a line
	# [default] space-before-tab: looks for spaces before tabs at the beginning of a line
	whitespace = space-before-tab,-indent-with-non-tab,trailing-space

[status]
	submodulesummary = true

[diff]
	submodule = log
	tool = nvimdiff

[difftool "nvimdiff"]
	cmd = /usr/local/bin/nvim -d -u ~/.vimrc \"$LOCAL\" \"$REMOTE\"

[log]
	showSignature = false

[rerere]
	enabled = true

[merge]
	conflictstyle = diff3

[color]
	ui = auto

[filesystem "Oracle Corporation|11.0.5|/dev/mapper/volgroup-home"]
	timestampResolution = 7000 nanoseconds
	minRacyThreshold = 17718 microseconds

[url "git@github.com:github"]

	insteadOf = "https://github.com/github"
	insteadOf = "github:github"
	insteadOf = "git://github.com/github"

[url "git@github.com:"]

	pushInsteadOf = "https://github.com/"
	pushInsteadOf = "github:"
	pushInsteadOf = "git://github.com/"

[url "git://github.com/"]

	insteadOf = "github:"

[url "git@gist.github.com:"]

	insteadOf = "gst:"
	pushInsteadOf = "gist:"
	pushInsteadOf = "git://gist.github.com/"

[url "git://gist.github.com/"]

	insteadOf = "gist:"
```

### GitHub SSH Connection

From your main dev machine, transfer your GitHub private key to the Pi using `scp`:

```bash
scp ~/.ssh/id_rsa user@10.0.0.20:~/.ssh/
```

### Automatically Start ssh-agent

SSH into your Pi.

You can use `ssh-agent` to manage our SSH keys. However, in order for that to work, `ssh-agent`
first needs to be started. To automatically start `ssh-agent` on login, append the following
contents to the `~/.bashrc`.

```bash
if [[ -z "$SSH_AUTH_SOCK" ]]; then
  eval "$(ssh-agent -s)"
fi
```

Then add the following settings to the `~/.ssh/config` file:

```conf
Host *
    Protocol 2
    # Ensure KnownHosts are unreadable if leaked.
    HashKnownHosts yes
    PasswordAuthentication no
    PubkeyAuthentication yes
    StrictHostKeyChecking ask
    ControlMaster auto
    ControlPath ~/.ssh/controlmaster-%r@%h:%p
    ControlPersist 2h
```

Whenever you want to work on a GitHub project from the Pi, just add the SSH private key to
ssh-agent and enter your passphrase, like so:

```bash
ssh-add ~/.ssh/id_rsa_github
```

```
Enter passphrase for /home/user/.ssh/id_rsa_github: **********
Identity added: /home/user/.ssh/id_rsa_github (user@gmail.com)
```

### Can you authenticate to GitHub?

Run the following command to see if you can authenticate with GitHub using your SSH key:

```bash
ssh -T git@github.com
```
<details>
<summary>Example Output</summary>

```
The authenticity of host 'github.com (140.82.113.4)' can't be established.
RSA key fingerprint is SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'github.com,140.82.113.4' (RSA) to the list of known hosts.
Hi user! You've successfully authenticated, but GitHub does not provide shell access.
```
</details>

## Clean Up

You've installed a lot of stuff. Space on the Pi is precious so uninstall all of the packages
that are no longer needed:

```bash
sudo apt-get autoremove -y
```
