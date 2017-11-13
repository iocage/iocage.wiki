# Setting Up an iocage Development Environment with PyCharm in FreeBSD

This document describes how to set up a complete PyCharm development environment for `iocage` in a FreeBSD 10.3 VM.

The goal is to have a workable system that is "good enough" for debugging and development, but underpowered for running a lot of jails. If you require more power, install on a VM with more RAM and CPU cores, or better yet, on a bare metal FreeBSD installation.

Once you have everything configured, you'll be able to do these 6 magical things:

- Edit your code in PyCharm as a normal user
- Run and debug your code in PyCharm as a normal user or as root (without hurting any kittens!)
- Run and debug your code in Python on the command line if you wish
- Run the pytest suites as a normal user or root
- Run iocage on the command line without installing it (run it directly from the source tree)

We use the might and power of Pycharm Virtual Environments, plus a few sneaky scripts to make this all possible.

Buckle up, let's get started!

## Overview

We will go through the following steps to achieve our magical PyCharm development environment for iocage:

- Configure base FreeBSD
- Set up basic PyCharm development environment for iocage
    - Set up basic PyCharm with a venv
    - Grab the iocage source
    - Install dependencies
        - pygit2 & libgit2
        - Cython & libzfs
        - Have PyCharm install the remaining dependencies
        - mock
    - Verify that we can run iocage as standard user in GUI and from CLI
    - Verify that we can run pytest as standard user from CLI
- Add the magic to let PyCharm run & debug iocage as root

## Install FreeBSD 10.3

Let's get started by creating a silly little 2-CPU VM with 4GB RAM and a 20GB HDD.

- From amd64 CD
- Hostname: pycharm-vm
- Full disk UFS, GPT
- doc, lib32, src
- sshd, ntpd, powerd
- create a user for me, with `csh` shell, and add me to the `wheel` group

### Patch FreeBSD:

As root,

```
freebsd-update fetch
freebsd-update install
shutdown -r now
```

### Install some packages:

As root,

```
pkg upgrade
pkg install sudo xauth xclock open-vm-tools
```

Run `visudo`, and modify it to allow wheel dudes to sudo.

### Allow X forwarding via ssh:

Edit /etc/ssh/sshd_config - uncomment these lines:

```
X11Forwarding yes
X11DisplayOffset 10
```

### Activate the open VM tools:

Put this stuff in /etc/rc.conf:

```
# Activate open VM tools
vmware_guest_vmblock_enable="YES"
vmware_guest_vmhgfs_enable="YES"
vmware_guest_vmmemctl_enable="YES"
vmware_guest_vmxnet_enable="YES"
vmware_guestd_enable="YES"
```

### Make it boot faster:

As root,

```
echo "autoboot_delay=3" >> /boot/loader.conf
```

### Enable UTF-8:

Edit the `/etc/login.conf` file. In the `default:` section, Add to the end of the `setenv` entry:

```
LC_COLLATE=C
```

And add this to the end of the `default:` section:

```
        :charset=UTF-8:\
        :lang=en_US.UTF-8:
```

Save the file, then do as root:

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

As root,

```
sysrc zfs_enable=YES
```

### Create our zpool:

Power off the VM, and add a second 20GB hard drive. Power it back on and create a zpool with no mountpoint (cos that's how I roll). Do this as root:

```
zpool create -O canmount=off -m none tank /dev/da1
```

## Set up local FreeBSD mirror FTP server

***In `iocage` version later than version 0.9.10 RC, support for FTP downloading has been removed. This section needs to be re-written to show how to set up a local FreeBSD mirror web server instead.***

To save massive amounts of time during testing, we should have access to an on-premises FreeBSD mirror FTP server. Let's just quickly create an anonymous FTP server inside our silly little VM.

We will need this directory structure in the `ftp` user's home directory:

```
9.3-RELEASE
10.3-RELEASE
11.0-RELEASE
```

With these files from each release in the each release directory:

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

Enable the FTP server at boot, and configure it server with some sensible options:

- Listen only on the loopback adapter
- Run in read-only mode
- Only allow anonymous logon
- Don't use `inetd`, rather spawn `ftpd` as a daemon

Do these as root:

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

### Base Tools - Python 3.6, git client, and PyCharm

Here we will install the fundamentals: Python 3.6, a git client, and PyCharm. Finally, we install pip.

```
pkg install python36 git-lite intellij-pycharm
python3.6 -m ensurepip
```

## PyCharm Setup

Ideally, we run PyCharm as an ordinary user, and use `sudo` for running & debugging iocage, pytesting, etc. I have been struggling for days to get it to all work smoothly, but have finally come up with a nice way to do it that doesn't harm kittens.

### PyCharm First Run

Do this as ordinary user. Notice that the version of PyCharm from FreeBSD packages is 2017.1 (as opposed to 2016.3 in the TrueOS repository).

SSH in to the box, start PyCharm:

```
ssh -X pycharm-vm.lan
pycharm &
```

Go through the first few dialogs that pop up:

- Do not import settings
- Accept the license agreement
- Accept the defaults in the Initial Configuration dialog
- Don't bother trying to set up Enable opening files from the command line, it'll just fail cos you're not root

### Set Up the Base Interpreter

Not strictly necessary for this, as we will be using PyCharm Virtual Environments, but nice to have for completeness. When the main welcome dialog box comes up, don't try to open anything, let's go straight to Configure > Settings > Project Interpreter

- Click the little gear wheel and select *Add Local*
- Browse to `/usr/local/bin/python3.6`
- Click OK

### Create a VirtualEnv

We are back at the main welcome dialog box, let's configure a second Project Interpreter - this time a VirtualEnv. Go back to Configure > Settings > Project Interpreter:

- Click the little gear wheel and select *Create VirtualEnv*
- Name: `iocage-env`
- Base Interpreter:
    - If you configured the base interpreter in the previous step, it should already be specified for you here as: *3.6.1 (/usr/local/bin/python3.6)*
    - If not, then browse to `/usr/local/bin/python3.6`
- Don't inherit global site-packages (we will soon install all the necessary packages inside the venv)
- Click OK and let it update the interpreter
- Click OK when it's finished, it'll update the interpreter, then take you back to the PyCharm welcome screen

Quit PyCharm. We will be working on the command line for a while now.

*Note: You can later activate the venv in terminal with:*

```
source ~/iocage-env/bin/activate.csh
```

*And deactivate the venv again in terminal with:*

```
deactivate
```

With the venv sourced on the command line, your main system Python and libraries are ignored. Inside the venv, you basically have a virgin environment with no libraries or packages installed. You can use multiple venvs with different versions of the same libraries, if you like. Handy for trying things out without messing up your main development environment. Very cool!

## Get the iocage Source Code

Easy peasy:

```
git clone --recursive https://github.com/iocage/iocage
```

## Install iocage Dependencies

This is where things can get tricky, especially as upstream libraries change over time. I have found this to be the safest and simplest way to get the necessary dependencies installed. Most important seems to be having both `pygit2` and `libgit2` at the same version level. The version of `Cython` in use can also be the source of problems when trying to compile `py-libzfs`.

### `libgit2` and `pygit2`

***UPDATE:*** *As of revision [865a1bb](https://github.com/iocage/iocage/commit/865a1bb113b5b80c3bea109178025bc4bcd437ef) `setup.py` now specifies needing `pygit2==0.25.1`, so you don't need to manually install pygit2 as described here - you can just let PyCharm install it along with the other dependencies. I'll leave the instructions here anyway, in case version conflicts arise in the future.*

At the time of this writing, the version of `libgit2` in the FreeBSD package repository (0.25.1) is older than the version that `pip` (or PyCharm) will install (0.26) (`setup.py` specifies needing `pygit2>=0.24.2`). To avoid the resulting conflict, we install `libgit2` from packages first, note its version number, then use `pip` to install the corresponding `pygit2` inside our venv.

Do this with the iocage-env venv *deactivated*:

```
sudo pkg install libgit2
```

***The following manual installation of `pygit2` is no longer needed, as of revision [865a1bb](https://github.com/iocage/iocage/commit/865a1bb113b5b80c3bea109178025bc4bcd437ef)***

Note the version that got installed - in my case, v0.25.1. So now let's source the iocage-env venv, and install v0.25.1 of `pygit2`:

```
source ~/iocage-env/bin/activate.csh
pip install pygit2=0.25.1
```

This should work fine, as iocage simply requires `pygit2` at version 0.24.2 or greater.

### `libzfs`

In order to build and install `py-libzfs`, we need to first install Cython. It should be enough to simply `pip install Cython` with the venv sourced, but at the time of this writing there are problems building `py-libzfs` with the current Cython v0.26. I have had success with v0.25.2, so I will install that now.

Do this with the venv sourced:

```
pip install Cython==0.25.2
```

Now we can build and install `py-libzfs`:

```
cd ~/iocage
cd py-libzfs && python3.6 setup.py build && python3.6 setup.py install
```

### Other dependencies

It should be sufficient to let PyCharm automatically install the rest of the dependencies. We will cover that in the next section.


## iocage Development

Fire up PyCharm and open ~/iocage. Just relax a bit and let it do its indexing things. At this point, PyCharm is using the host's base Python 3.6 interpreter. The first thing we need to do is tell PyCharm to use our nice *iocage-env* venv, which already has a few dependencies installed:

- File > Settings > Project Interpreter
- Choose *3.6.1 virtualenv at ~/iocage-env*
- Click OK

Now open main.py. It works a bit, then complains that it's missing some requirements. *Note: pygit2 and libzfs should **not** be among them! If the project interpreter is correctly set to our iocage-env venv, they should already be installed*. The remaining requirements end up getting nicely installed in the venv's site packages.

If all is well, you should be able to run main.py in the GUI now, and see in the console the standard usage message that iocage always gives when run without parameters.

To run it with a parameter, for example `iocage list`, open up iocage/main.py, go to Run > Edit Configurations... Python > main. In the script parameters field you can enter `list` (or whatever command you want to run).

So now we can run iocage from source inside PyCharm. That's swell, but we also want to be able to run from source on the command line. As a final touch, let's create a "fake" `iocage` executable. Put this in ~/iocage-env/bin/iocage:

```
#!/bin/sh
/usr/home/<username>/iocage-env/bin/python /usr/home/<username>/iocage/iocage/main.py "$@"
```

And make it executable:
```
chmod +x ~/iocage-env/bin/iocage
```

If you try to run this new "fake" iocage from the command line at this point, you will get errors complaining that there is *"No module named 'iocage'"*. We didn't get this error when running from inside PyCharm, because it sets the `PYTHONPATH` environment variable for us. We need to modify our *activate.csh* script to do the same for us on the CLI.

First, deactivate the iocage-env venv:

```
deactivate
```

Now edit *~/iocage-env/bin/activate.csh*, and add this line to it, near the top of the file:

```
setenv PYTHONPATH "/home/<username>/iocage"
```

Finally, source the venv again:

```
source ~/iocage-env/bin/activate.csh
```

Now we can run a fake little iocage from the CLI as a standard user, but it's actually running straight out of our source tree. Sweet!

The foundation is now in place, all that remains is the holy grail of running and debugging as root in both PyCharm and on the command line.

### The Icing on the Cake - Prepare for Run/Debug as root in PyCharm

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
jamie pycharm-vm = (root) NOPASSWD: /usr/home/jamie/iocage-env/bin/python
```

We need our `PYTHONPATH` environment variable preserved after the `sudo` so put this in there as well:

```
Defaults    env_keep += PYTHONPATH
```

Now create a script for launching python with sudo. This will be used by PyCharm. Save it as `python-sudo.sh` in the venv's bin directory:

```
#!/bin/sh
sudo ~/iocage-env/bin/python "$@"
```

And make it executable:

```
chmod +x ~/iocage-env/bin/python-sudo.sh
```

At this point, running `sudo iocage` from the command line should work.

Now we can configure PyCharm to use this script. 

- File > Settings > Project Interpreter
- Click the little gear icon
- Choose "More..."
- Click the green plus icon to add a new interpreter (Add Local)
- Select your new python-sudo.sh script as the interpreter
- Click the green edit pencil, so you can edit this new interpreter
- Give it a sensible name, for example: *Python 3.6.1 virtualenv at ~/iocage-env (as root)*

The result is that you now have three Python interpreters to choose from. The base interpreter at /usr/local, the initial venv which runs your programs as a standard user (probably at ~/iocage-env), and the last venv, that you renamed to ~/iocage-env (as root), which runs your programs as root using the `python-sudo.sh` script.

That should be it! Now things run inside PyCharm should be run as root when you select this last interpreter. If you get an error complaining that it can't set it up, that the SDK seems invalid, then check the path in your python-sudo.sh script, and verify that it actually runs without asking for a password - source the venv and test it!

## Test with pytest

The last step in getting our complete development environment up and running is making sure we can run all the nice test suites. 

### Prepare the Test Environment

Logged on as an ordinary user, `source` the `iocage-env` venv, cd to `~/iocage` and try running `pytest`. You'll see that a module is missing - We need to install the `mock` module:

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

As an ordinary user, inside the venv, we'll use `sudo` to run basic functional tests:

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

get_test.py fails here, complaining that we haven't mounted *fdescfs*. Let's just add this to our system's */etc/fstab*:

```
fdesc /dev/fd fdescfs rw 0 0
```

Run the full battery again, and enjoy the success.

## Other PyCharm Tweaks

Not necessary to get all this working, but needed if you actually want to start contributing ;)

### Markdown support for PyCharm

Markdown is boss. Install the plugin for it:

- File > Settings > Plugins
- Type in *markdown*
- Click *Search in repositories*
- Chosse *Markdown support* (or one of the other ones if you prefer)
- Click *Install*
- Restart PyCharm when it asks

### Brandon's Code Nazi Editor Settings

***TODO: set this up and export the config so it can later be pasted/imported for next time this all needs to be set up***

## Debugging Tips

### Create Multiple Debug Configurations for Different CLI parameters

One way to go about passing in CLI parameters is to set up multiple debug configurations for main.py:

Go to Run > Edit Configurations. Select `main`. Let's rename this to "01 - usage" and hit Apply. Now and hit the copy button. Name it for the command you want, for example: "02 - activate" and put in the CLI parameters in the Script parameters field, for example "activate tank".

Some handy configurations to define:

- activate
- fetch 10.3
- create jail1
- start jail1

***TODO: a custom create to make a VIMAGE jail using VLANs and DHCP***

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

### Examples on the CLI

So let's create a little test jail, with VIMAGE stack:

```
sudo iocage create --name testjail.lan --release 10.3-RELEASE
sudo iocage set host_hostname=testjail testjail.lan
ifconfig vlan40 create vlan 40 vlandev jails
ifconfig jails up
ifconfig vlan40 up
ifconfig bridge0 create
ifconfig bridge0 addm jails
ifconfig bridge0 up
sudo iocage set vnet=on testjail.lan
sudo iocage set ip4_addr="vnet0|10.1.2.100/25" testjail.lan
sudo iocage set defaultrouter=10.1.2.1 testjail.lan
```

***TODO: More examples***

## Troubleshooting

### iocage won't from from command line

If you get error in main.py complaining about no module named 'iocage', did you remember to add PYTHONPATH to activate.csh?

### `py-libzfs` or `pygit2` or `libgit2` won't install

Did you remember to create the `python-sudo.sh` script in your virtual environment's *bin* directory and change the project interpreter to use it?

Did you remember to edit `~/iocage-env/bin/activate.csh`, and add `PYTHONPATH` to it?

Did you end up with `libgit2` from packages at, say, version 0.25.1, and `pygit2` from pip or PyCharm at, say, version 0.26? That will cause problems. Best to start by installing `libgit2` from packages, note the version number you got, say 0.25.1, then `pip install pygit2==0.25.1`.

Getting errors Cythoning `py-libzfs`? This seems to be a problem with Cython v0.26. I have had success with v0.25.1. Remove the offending Cython with `pip uninstall Cython` then `pip install Cython==0.25.1`.

### Breakpoints don't work:

If your breakpoints aren't working (or only breakpoints in *main.py* are working), then you have forgotten to preserve PYTHONPATH in your sudoers file.

### `pip` doesn't work:

If pip doesn't work, you probably forgot to install the `llvm40` package

### PyCharm doesn't run as root

If you've set up everything correctly, but it's not running iocage as root from within PyCharm, make sure you have selected the `python-sudo.sh` Project Interpreter.

### Vimage jails won't start

Come on... install a new 

## References

### Run/Debug as root in PyCharm

Without Eric's guide, none of this would have been possible - it's great!

http://esmithy.net/2015/05/05/rundebug-as-root-in-pycharm/

### HOWTO Video

I made a video showing the process of setting up the complete development environment on a fresh VM. It was made in the spring of 2017, and a few small things have changed since then, but it's still good.

https://youtu.be/QdeUMK3dkco

---

Jamie Lodberg

2017-08-09