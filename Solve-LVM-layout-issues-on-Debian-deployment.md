# The grub-install hangs with udev warnings

## Problem
If you are using LVM for the disk layout and you realize that the deploy is not finishing, then you get into the ephemeral machine and you check the /var/log/cloud-init-output.log file finding the following error:
```
May 14 16:18:30 ABCDEFG cloud-init[2346]: Generating grub configuration file ...
May 14 16:18:39 ABCDEFG systemd[1]: Starting Cleanup of Temporary Directories...
May 14 16:18:39 ABCDEFG systemd[1]: Started Cleanup of Temporary Directories.
[...]
May 14 16:31:23 ABCDEFG cloud-init[2346]:   WARNING: Device /dev/loop0 not initialized in udev database even after waiting 10000000 microseconds.
May 14 16:31:33 ABCDEFG cloud-init[2346]:   WARNING: Device /dev/sda not initialized in udev database even after waiting 10000000 microseconds.
```
What is going on is that the grub install tries to access udev in order to get the storage devices, which —when chrooted— is not present/mounted. This was detected while using LVM for the storage layout, so the root cause of the hang was that (vgs was the guilty one).
```
ubuntu@ABCDEFG:~$ pstree
systemd─┬─accounts-daemon───2*[{accounts-daemon}]
        ├─agetty
        ├─atd
        ├─cloud-init─┬─python3───python3───unshare───apt-get───dpkg───frontend───grub-efi-amd64.───grub-mkconfig───00_header───grub-probe───vgs
        │            └─sh───tee
```
When you request a deploy, MaaS deploys first (through netboot) an ephemeral Ubuntu. That Ubuntu runs Curtin, which downloads the OS you want and configures it. In order to do that, it extracts the OS to the physical storage and chroot into it before starting the config process. The key here is the chroot. The problem when introducing the LVM storage is that the lvm2 pkg on debian seems to have a bug. When you run it from a chroot environment, it hangs trying to query udev for devices.

## Solution
The solution to this problem was pretty easy (once detected the root cause of course). Customize (once again) the preseeds file for custom OS (curtin_userdata_custom) and add a _curthooks_command_
```
[...]
kernel:
  fallback-package: linux-image-amd64
  package: linux-image-amd64
[...]
 
curthooks_commands:
  000_mount_udev: mkdir $TARGET_MOUNT_POINT/run/udev; mount --bind /run/udev $TARGET_MOUNT_POINT/run/udev
[...]
```