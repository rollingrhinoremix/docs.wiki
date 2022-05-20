# Rolling Rhino Remix - Quick Start Guide (Standard Installation)

Welcome to the Quick Start Guide for Rolling Rhino Remix! Thank you for installing our Linux distribution. This distribution is the collective work of a few contributors.

* This guide assumes that you have already installed Rolling Rhino Remix, if you have not then please follow our [Installation guide](https://rollingrhino.org/docs-install). This guide also assumes you have selected the Standard Install in the Ubiquity installer. If you have selected the minimal install, then you will be required to read the minimal installation guide.

So firstly, congratulations on installing Rolling Rhino Remix! Each .iso image is created utilizing an Ubuntu Daily Build, so you may already notice a few features that have not yet released in Ubuntu.

The first step you will have to take once you have booted into your desktop is to open a terminal. Rolling Rhino Remix currently does not have any graphical means for updating and initializing the system. Once you have opened a terminal you will need to run the following command:

`rhino-init`

This will initialize Rolling Rhino Remix. It will replace `/etc/apt/sources.list` with the Ubuntu devel repositories (as opposed to the next Ubuntu release). Once it has completed this, it will automatically begin to update your system with the latest from the devel repositories. Once your system has updated please reboot to begin the next step. You will not be required to run rhino-init again once you have completed this step.

Once your system has been rebooted you will need to open a second terminal and run:

`rhino-update`

This command will be the command that you will use to update your system. It will update your system via apt as well as provide the latest tools that we develop and the latest Linux kernel direct from the Ubuntu mainline repository. This tool was developed so that we are able to easily provide updates to the Rolling Rhino Remix desktop, as well as provide the latest Linux kernel binaries. Once this has completed please reboot to begin utilizing your system.

Once you have done this you are able to utilize your system! It is recommended that you run rhino-update at least once per week so that you will not miss any crucial updates. Rolling Rhino Remix is able to be used just like any other Ubuntu system, the only difference is that you will need to use rhino-update to update. The installation and removal of applications does not change and is not supported by rhino, you will need to use APT or Snaps instead.

If you wish to configure your updates using our `rhino-config` command, please refer to our rhino-config Wiki page.