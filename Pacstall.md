# Rolling Rhino Remix - Pacstall Documentation

We have recently integrated [Pacstall](https://pacstall.dev/) into Rolling Rhino Remix. Pacstall is a piece of software intended to bring the experience of the “Arch User Repository” to Ubuntu. We have worked closely with the developers with Pacstall to best integrate it into our system. Pacstall has to be manually enabled with [rhino-config](https://rollingrhino.org/docs-rhino-config). To enable it please read the [rhino-config documentation](https://rollingrhino.org/docs-rhino-config), which will provide the steps necessary to enable Pacstall onto your system.

You are able to browse the [Pacstall package list](https://pacstall.dev/packages?page=0) to see a list of available packages installable via Pacstall.

Pacstall Commands:

* `pacstall -I [Package Name]` - This will install a selected package from Pacstall.
* `pacstall -R [Package Name]` - This will remove an installed package from your system.
* `pacstall -S [Package Name]` - This will search to see if a package exists with that name.
* `pacstall -V` - This will tell you which version of the package you have installed.
* `pacstall -H` - This will provide you with other help commands for Pacstall.

To upgrade your Pacstall packages, please use `rhino-update`, this will update Pacstall as well as all of the applications you have installed from it.