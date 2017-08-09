# Setting Up an iocage Development Environment with PyCharm in FreeBSD

This document describes how to set up a complete PyCharm development environment for `iocage` in a FreeBSD 10.3 VM.

Once you have everything configured, you'll be able to do these 6 magical things:

- Edit your code in PyCharm as a normal user
- Run and debug your code in PyCharm as a normal user or as root (without hurting any kittens!)
- Run and debug your code in Python on the command line if you wish
- Run the pytest suites as a normal user or root
- Run iocage on the command line without installing it (straight from the source tree)

We use the might and power of Pycharm Virtual Environments, plus a few sneaky scripts to make this all possible.

Buckle up, let's get started!

## Install FreeBSD 10.3

Let's get started by creating a silly little 2-CPU VM with 4GB RAM and a 20GB HDD.

- From amd64 CD
- Hostname: pycharmvm
- Full disk UFS
- doc, lib32, src, ports
- sshd, ntpd, powerd
- create a user for me, with `csh` shell, and add me to the `wheel` group

### Patch FreeBSD:

```
freebsd-update fetch
freebsd-update install
shutdown -r now
```

### Install some packages:

```
pkg upgrade
pkg install sudo xclock x11auth open-vm-tools
```

Run `visudo` to allow wheel dudes to sudo. Also in /etc/ssh/sshd_config, allow X forwarding.

### Activate the open VM tools:

Put this stuff in /etc/rc.conf:

```
vmware_guest_vmblock_enable="YES"
vmware_guest_vmhgfs_enable="YES"
vmware_guest_vmmemctl_enable="YES"
vmware_guest_vmxnet_enable="YES"
vmware_guestd_enable="YES"
```

### Make it boot faster:

```
echo "autoboot_delay=3" >> /boot/loader.conf
```

### Enable UTF-8:

Edit the `/etc/login.conf` file. Add to the `setenv` part:

```
LC_COLLATE=C
```

And add this to the end of the `default:` section:

```
        :charset=UTF-8:\
        :lang=en_US.UTF-8:
```

then do as root:

```
cap_mkdb /etc/login.conf
```

### Optional - VIMAGE Kernel

If you want to experiment with VIMAGE jails, then you will need to build a custom kernel with support for this.

Create a new kernel config file, in */usr/src/sys/amd64/conf/*, save it as *VIMAGE*:

```
# VIMAGE kernel config for iocage

include GENERIC
ident   VIMAGE

# Add VNET/Vimage support:
options VIMAGE

# This was apparently fixed in 2009 and is not needed anymore:
#nooptions  SCTP

# Only "needed" for hosts older than FreeBSD 10.2:
#options    RACCT
#options RCTL
```

Build and install the kernel (do this as root):

```
cd /usr/src
make buildkernel KERNCONF=VIMAGE
make installkernel KERNCONF=VIMAGE
```

Notes:

- About why SCTP doesn't need to be disabled: https://wiki.freebsd.org/VIMAGE/TODO
- About why RACCT and RCTL are only needed if on < FreeBSD 10.2: http://www.freebsd.org/doc/handbook/security-resourcelimits.html

### Enable ZFS:

```
sysrc zfs_enable=YES
```

### Create our zpool:

Power off the VM, and add a second 20GB hard drive. Power it back on and create a zpool with no mountpoint (cos that's how I roll):

```
zpool create -O canmount=off -m none tank /dev/da1
```

## Set up local FreeBSD mirror FTP server

***TODO: Add a local, lightweight web server to the mix, for the freebsd-update process***

To save massive amounts of time during testing, we should have access to an on-premises FreeBSD mirror FTP server. Let's just quickly create an anonymous FTP server inside our silly little VM.

We will need this directory structure in the `ftp` user's home directory:

```
9.3-RELEASE
10.3-RELEASE
11.0-RELEASE
```

Put these files from each release in the each release directory:

```
MANIFEST
base.txz
doc.txz
lib32.txz
```

Create the ftp user, with username `ftp`. Just use `adduser` for this as usual.

Log on as `ftp` and start making some directories and files:

```
mkdir 9.3-RELEASE 10.3-RELEASE 11.0-RELEASE
```

Copy the distribution files in (just grab them from ftp.freebsd.org or install DVDs or whatever)

Enable the FTP server at boot, and configure it server with some appropriate options:

- Listen only on the loopback adapter
- Run in read-only mode
- Only allow anonymous logon
- Don't use `inetd`, rather spawn `ftpd` as a daemon

```
sysrc ftpd_enable=YES
sysrc ftpd_flags="-ADr -a 127.0.0.1"
```

Start the service:

```
service ftpd start
```

Cool beans. Now we will save a lot of time and bandwidth when testing, as we can just specify `localhost` as the FTP server to download FreeBSD install files from.

## Install Development Tools

Do this stuff as root:

```
pkg install git python36 llvm40
python3.6 -m ensurepip
pkg install intellij-pycharm
```

## PyCharm Setup

Ideally, we run PyCharm as an ordinary user, and use `sudo` for running & debugging iocage, pytesting, etc. I have been struggling for days to get it to all work smoothly, but have finally come up with a nice way to do it that doesn't harm kittens.

### PyCharm First Run

Do this as ordinary user. Notice that the version of PyCharm from FreeBSD packages is 2017.1 (as opposed to 2016.3 in the TrueOS repository).

SSH in to the box, start PyCharm:

```
ssh -X pycharmvm.lan
pycharm &
```

Go through the first few dialogs that pop up:

- Do not import settings
- Accept defaults
- Don't bother trying to set up a command-line thing, it'll just fail cos you're not root

### Create a VirtualEnv

When the main welcome dialog box comes up, don't try to open anything, let's go straight to Configure > Settings > Project Interpreter

- Hit the little gear wheel and select Create VirtualEnv
- Name it iocage-env
- Browse to /usr/local/bin/python3.6 for Base Interpreter
- Don't inherit global site-packages
- Hit ok and let it update the interpreter

You can later activate the venv in terminal with:

```
source ~/iocage-env/bin/activate.csh
```

Before you do that though, let's add the final touch of configuring this venv to allow use of sudo when running python3.6.

### Prepare for Run/Debug as root in PyCharm

Configure python3.6 in our iocage venv to run without password with sudo:

```
sudo visudo -f /usr/local/etc/sudoers.d/iocage-env-python
```

Add a line of the form:

```
<user> <host> = (root) NOPASSWD: <full path to python>
```

For example:

```
jamie pycharmvm = (root) NOPASSWD: /usr/home/jamie/iocage-env/bin/python
```

We need our `PYTHONPATH` environment variable preserved after the `sudo` so put this in there as well:

```
Defaults	env_keep += PYTHONPATH
```

Now create a script for launching python with sudo. Save it as python-sudo.sh in the venv's bin directory:

```
#!/bin/sh
sudo ~/iocage-env/bin/python "$@"
```

And make it executable:

```
chmod +x ~/iocage-env/bin/python-sudo.sh
```

Now configure PyCharm to use this script. Assuming you're back at the PyCharm welcome screen:

- Configure > Settings > Project Interpreter
- Click the little gear icon
- Choose "More..."
- Click the green plus icon to add a new interpreter (Add Local)
- Select your new python-sudo.sh script as the interpreter

That should be it! Now things run inside PyCharm should be run as root when you select this Interpreter. If you get an error complaining that it can't set it up, that the SDK seems invalid, then check the path in your python-sudo.sh script, and verify that it actually runs without asking for a password - source the venv and test it!

Oh, one last thing that I have found solved problems with running in the CLI that were not a problem running from the GUI. Under Edit Configurations... there are a couple of boxes checked that add content and source roots to `PYTHONPATH`. We need to achieve somthing similar in the CLI venv, else it'll complain that module iocage is not found.

Edit ~/iocage-env/bin/activate.csh, and add this line to it:

```
setenv PYTHONPATH "/home/<username>/iocage"
```

### Install iocage Dependencies in PyCharm

Do all this stuff logged on as a standard user, with the iocage venv sourced.

#### Install Cython in the venv:

```
pip install Cython
```

#### Load the Cython stuff in PyCharm

(do this as root outside the venv):

```
python3.6 /usr/local/share/pycharm/helpers/pydev/setup_cython.py build_ext --inplace
```

## iocage Development

In home directory, grab the iocage source:

```
git clone --recursive https://github.com/iocage/iocage
```

Build the ZFS libraries (inside the venv):

```
cd iocage
cd py-libzfs && python3.6 setup.py build && python3.6 setup.py install
```

Now open the ~/iocage in PyCharm. Just relax a bit and let it do its indexing things. Now open main.py. It works a bit, then complains that it's missing some requirements. Install them. (They end up nicely in the venv site packages)

As a final touch is to create a "fake" `iocage` executable. Put this in ~/iocage-env/bin/iocage:

```
#!/bin/sh
~/iocage-env/bin/python ~/iocage/iocage/main.py "$@"
```

And make it executable:
```
chmod +x ~/iocage-env/bin/iocage
```

Now we can run a fake little iocage from the CLI, but it's actually running straight out of our source tree. Run `iocage` on its own to run it as a standard user, or `sudo iocage` to run as root. Sassy!

If all is well, you should be able to run main.py in the GUI now, and see in the console the standard usage message that iocage always gives when run without parameters.

To run it with a parameter, for example `iocage list`, open up iocage/main.py, go to Run > Edit Configurations... Python > main. In the script parameters field you can enter `list` (or whatever command you want to run).

To run as root, just go to the Project Interpreter settings, and make sure the iocage-env (1) is selected. To run as standard user, select the other one.

## Test with pytest

The last step in getting our complete development environment up and running is making sure we can run all the nice test suites. 

### Prepare the Test Environment

Logged on as an ordinary user, `source` the `iocage-env` venv, cd to `~/iocage` and try running `pytest`. You'll see that a module is missing: We need to install the `mock` module

```
source ./iocage-env/bin/activate.csh
cd ~/iocage
pytest
```

Install `mock` in the venv:

```
pip install mock
```

Now pytest can be run as an ordinary to do unit tests, or sudo'd to run the full battery.

### Unit Tests

As an ordinary user, inside the venv, do this to run only the unit tests:

```
cd ~/iocage
pytest
```

Notice that we get a message at the end about having skipped `conftest.py`, needing to be root to run. That's fine, that's cool.

### Functional Tests

As an ordinary user, we'll `sudo` to run basic functional tests:

```
cd ~/iocage
sudo pytest
```

Again `conftest.py` is skipped, but this time because a zpool wasn't specified. Glorious!

And the full-on cavalcade of tests:

***Note: This will destroy all iocage datasets on the specified zpool! So specify your development pool here, not production!***

```
cd ~/iocage
sudo pytest --zpool="tank" --server="localhost" --release="10.3-RELEASE"
```

## Other PyCharm Tweaks

Not necessary to get all this working, but needed if you actually want to start contributing ;)

### Markdown support for PyCharm

***TODO: Markdown is boss, install the plugin for it***

### Brandon's Code Nazi Editor Settings

***TODO: set this up and export the config so it can later be pasted/imported for next time this all needs to be set up***

## Debugging Tips

### Create Multiple Debug Configurations for Different CLI parameters

One way to go about passing in CLI parameters is to set up multiple debug configurations for main.py:

Go to Run > Edit Configurations. Select `main`. Let's rename this to "01 - usage" and hit Apply. Now and hit the copy button. Name it for the command you want, for example: "02 - activate" and put in the CLI parameters in the Script parameters field, for example "activate tank".

Some handy configurations to define:

- activate
- fetch 10.3
- create 


### Debugging and Running on the CLI

Running from the command line is simple enough. For example run the `clean` command:

```
cd ~/iocage/iocage
python-sudo.sh main.py clean --all
```

Better yet, make a script for that too. Save this as `~/iocage-env/bin/iocage` and make it executable:

```
#!/bin/sh
sudo /usr/home/jamie/iocage-env/bin/python -i /usr/home/jamie/iocage/iocage/main.py "$@"
```

## References

http://esmithy.net/2015/05/05/rundebug-as-root-in-pycharm/

https://youtu.be/QdeUMK3dkco

---

Jamie Lodberg

2017-04-30