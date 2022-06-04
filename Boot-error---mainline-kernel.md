# Mainline Kernel - Boot Error

If you have secure boot enabled, and have installed the mainline Linux kernel via `rhino-config enable -m` and `rhino-update`, then you may receive an error when attempting to boot into your system with this kernel. 

<img src="https://media.discordapp.net/attachments/962446515316600832/980954251129933824/rn_image_picker_lib_temp_c5130e73-63dd-4b68-b2c9-a37ac4ee367a.jpg?width=485&height=647" alt="" width="25%" />

Since the mainline kernels are not signed for secure boot, they will display that they have an invalid or "bad shim signature" - Many distributions do not support secure boot, and while Rolling Rhino Remix currently does, our mainline kernel configuration does not support it. If you wish to utilize the mainline kernel, it is recommended to disable secure boot however the builtin kernel/Ubuntu's generic one works with secure boot.