<div class="header">
            <div class="header-content">
                <img src="../assets/images/rolling_rhino_circle.png" alt="Rolling Rhino Logo (Light version)" width="20%" height="20%">
                <h1>Rolling Rhino Remix - Documentation</h1>
                <h3>Here you will find the official documentation for Rolling Rhino Remix</h3>
            </div>
        </div>

<h1>Rolling Rhino Remix - rhino-init Documentation</h1>

<div class="information">
            <div class="content">
                <h1>Rolling Rhino Remix - rhino-init Documentation</h1>
                <p>The rhino-update command will be the command that you will use to update your system. It will update your system via apt as well as provide the latest tools that we develop. The update utility is largely configured by <a href="https://rollingrhino.org/docs-rhino-config">rhino-config</a> which allows for you to enable additional settings such as the automatic installation of the mainline Linux kernel and the removal of snapd from the system. Both of these settings can be read about more in the <a href="https://rollingrhino.org/docs-rhino-config">rhino-config documentation</a>. This tool was developed so that we are able to easily provide updates to the Rolling Rhino Remix desktop, as well as provide the latest Linux kernel binaries and other configurations. It is recommended that you use this command as opposed to <code>apt update &amp;&amp; apt upgrade</code> that is more common on standard Ubuntu desktops.</p>
                <p>• Rhino Update will update all applications available in your package repositories. If you have not disabled Snaps via <code>rhino-config</code> then all Snaps will be automatically updated as well.</p>
                <p>To run rhino-update you will need to open a new terminal and run <code>rhino-update</code>, once you have done this please reboot your system.</p>
                <p>If the script is unable to be completed then you may be unable to run rhino-update again due to the update directory already existing. To fix this just type <code>rm -rf ~/rhinoupdate</code> and then retry.</p>
            </div>
        </div>