# Here you can read important notes about all releases (newer releases always at top)

## Release: 0.2 custom generic version

[Watch the video about this release](https://youtu.be/5lWsozTy8iU)

There some issues with grub bootloader installation , read guide about solving grub issues https://orlovskyconsulting.de/index.php/interesting-articles/custom-t2-linux/grub-install-linux
Quemu installation works too, but you need manually via grub console boot the installation, the reason behind of it , some grub unable to install the loader, yes i know about different Quemu features.
Still if you need install on quemu you need install grub2 manually **[as described in the article](https://orlovskyconsulting.de/index.php/interesting-articles/custom-t2-linux/grub-install-linux)**.

## Release: 0.1 piledriver only!
1. **Bootloader installation fails**, here is solution: [read free guide how to fix it](https://orlovskyconsulting.de/index.php/interesting-articles/custom-t2-linux/grub-install-linux)
2. **Missing libreadline and libhistory in /lib64 :**  [read free guide how to fix it](https://orlovskyconsulting.de/index.php/interesting-articles/custom-t2-linux/grub-install-linux)
3. **Default root password not set, i cant login!**
[Read free guide how to fix it](https://orlovskyconsulting.de/index.php/interesting-articles/custom-t2-linux/linux-repair-guide)
When you manage into rescue shell, just use **passwd root** and set new password for root!
