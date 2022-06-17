# Rolling Rhino Remix - Quick Start Guide (Minimal Installation)

Welcome to the Quick Start Guide for Rolling Rhino Remix! Thank you for installing our Linux distribution. This distribution is the collective work of a few contributors.

* This guide assumes that you have already installed Rolling Rhino Remix, if you have not then please follow our [Installation guide](https://github.com/rollingrhinoremix/docs/wiki/Installation-guide). 
* This guide also assumes you have selected the Minimal Install option on the Ubiquity installer. If you have selected the Standard installation option, then you will be required to read the Quick Start guide for the Standard installation.

So firstly, congratulations on installing Rolling Rhino Remix! Each .iso image is created utilizing an Ubuntu Daily Build, so you may already notice a few features that have not yet released in Ubuntu.

## Connect to the internet:

Most of this was taken from [Ubuntu Docs - Configure WiFi Connections](https://ubuntu.com/core/docs/networkmanager/configure-wifi-connections)
If you are using ethernet then this will not apply to you, as ethernet is automatically detected and enabled by the installer. If you require wireless internet (WiFi), then these steps apply to you:
First turn on the wifi with `nmcli r wifi on` what wifi drivers are available run `nmcli d`
note that `lo` is not a wifi driver, if there is something like `wlp5s0` then that's what your looking for. If there is a `enp4s0` or `wlan0`
then that is most likely your Ethernet. After use `nmcli d wifi list` to list the available connections.
To connect to a wifi connection use `nmcli d wifi connect (SSID) password (connection password)`.
To have NetworkManager automatically start on boot, please run `sudo systemctl enable NetworkManager.service`

## Initialize the system:

The first step, once you have connected to the internet, you will have to take once you have booted into your desktop is to open a terminal. Rolling Rhino Remix currently does not have any graphical means for updating and initializing the system. Once you have opened a terminal you will need to run the following command:

`rhino-init`

This will initialize the configuration in `$HOME/.rhino/` to make it ready and also update the system.
(previously you had to do this to switch to `devel` repositories.)

After that you can run to do a full upgrade if you want.

`rhino-update`

This command will be the command that you will use to update your system. It will update your system via apt as well as provide the latest tools that we develop and the latest Linux kernel direct from the Ubuntu mainline repository. This tool was developed so that we are able to easily provide updates to the Rolling Rhino Remix desktop, as well as provide the latest Linux kernel binaries. Once this has completed please reboot (optional, highly recommended) to begin utilizing your system.

Once you have done this you are able to utilize your system! It is recommended that you run rhino-update at least once per week so that you will not miss any crucial updates. Rolling Rhino Remix is able to be used just like any other Ubuntu system, the only difference is that you will need to use rhino-update to update all the packages and rhino-* utils (rhino-deinst, rhino-config, etc). The installation and removal of applications does not change and is not supported by rhino, you will need to use APT or Snaps instead.

If you wish to configure your updates using our `rhino-config` command, please refer to our [rhino-config Wiki page](https://github.com/rollingrhinoremix/docs/wiki/rhino-config).

* If you wish to install a Desktop Environment or a Window Manger, please read the [rhino-deinst documentation](https://github.com/rollingrhinoremix/docs/wiki/rhino-deinst).

- It is no longer recommended to install applications via apt, but rather Nala. A libapt-pkg front-end which speeds up downloads and makes the output more human readable. To learn how to utilise Nala please read our documentation [here](https://github.com/rollingrhinoremix/docs/wiki/nala).