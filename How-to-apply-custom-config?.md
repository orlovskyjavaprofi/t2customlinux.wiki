# First of all you should always start from the T2 Linux upstream 
**svn co https://svn.exactcode.de/t2/trunk t2-trunk**

Then you can clone my custom config repo **(main branch !)** and **compare and apply/change all desc files with upstream** , i recommend build per one package:
like following: **./scripts/Build-Target -cfg system -job 5-packagename**

**[In any case read my free guide how to build t2 linux](https://orlovskyconsulting.de/index.php/interesting-articles/custom-t2-linux/tech-guide-building-custom-linux)**

## Very important i can't guarantee that my desc files will be compatible with upstream versions, that's not why i created this repo! 

After you applied my custom configs, you can even **[compare packages](https://github.com/orlovskyjavaprofi/t2customlinux/blob/main/packages)** , **and disable or enable in your build.**

If you get stuck or wish to report issue with my custom configs, **please notice i do not provide support** , i do update from time to time my configs, but dont expect that it would be done on constant pace , i have other responsibilities.

## Very important!
In order to build our version of T2 Linux , you need our custom build scripts look **[at this repo](https://github.com/orlovskyjavaprofi/t2customlinux/tree/main/configs/installscripts)** 

**copy [build_initrd.sh](https://github.com/orlovskyjavaprofi/t2customlinux/blob/main/configs/installscripts/build_initrd.sh) to t2-trunk/target/share/install**

**copy  [build_stage2.sh](https://github.com/orlovskyjavaprofi/t2customlinux/blob/main/configs/installscripts/build_stage2.sh) to t2-trunk/target/share/install**

# Additionally you can use our tools for improved building experience:

**[t2inst.sh](https://github.com/orlovskyjavaprofi/t2customlinux/blob/main/ExternalServersConfigs/t2inst.sh) installs package into your host , this is needed for building toolchain first! Example: t2inst.sh dropbear** 

**[createimage.sh](https://github.com/orlovskyjavaprofi/t2customlinux/blob/main/ExternalServersConfigs/createimage.sh) this creates custom t2 linux image and kick so to speak build pipeline**

**[createcustomt2linuxiso.sh](https://github.com/orlovskyjavaprofi/t2customlinux/blob/main/ExternalServersConfigs/createcustomt2linuxiso.sh) this creates iso of your finale custom t2 linux image**

## Even more tools?

[setupdropbear.sh](https://github.com/orlovskyjavaprofi/t2customlinux/blob/main/ExternalServersConfigs/setupdropbear.sh) create directory for dropbear keys , assumption that you already installed dropbear otherwise it wont work!

**[ftpusersetup.sh](https://github.com/orlovskyjavaprofi/t2customlinux/blob/main/ExternalServersConfigs/ftpusersetup.sh)** this creates necessary directory and user for accessing ftp , basically you don't need to type per hand stuff anymore , installation of vsftpd should be done exactly as explained in the **[vsftpd installation guide](https://orlovskyconsulting.de/index.php/interesting-articles/custom-t2-linux/vsftpd-linux)**

**If you need our branding that the build which your create was done by our template you can use [init files](https://github.com/orlovskyjavaprofi/t2customlinux/blob/main/configs/installscripts/)**

### Consider this repo as template for your custom t2 linux, my main goal to stay consistent and have stable bridge/backup for **my version of T2 Linux.**