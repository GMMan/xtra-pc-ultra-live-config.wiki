Building the live image
=======================

Prerequisites
-------------
- You need a copy of Debian or derivative that contains the `live-build`
  package.
- 16GB of disk space. The build process will download a lot of packages and
  generate a few copies of rootfs data.

`live-build` project setup
--------------------------
1. Install `live-build`
   ```sh
   apt install live-build
   ```
2. Create a new directory somewhere for the config and enter it.
3. Download the config
   ```sh
   lb config --config https://github.com/GMMan/xtra-pc-ultra-live-config.git
   ```
4. Please check file permissions in `config/includes.chroot` as per the README. In particular, you should change the permissions in `/etc/sudoers.d`
   ```sh
   chmod 440 config/includes.chroot/etc/sudoers.d/*
   ```
5. Build the image (you must run this with root privileges)
   ```sh
   sudo lb build
   ```
6. After it's completed, you should have a new CD image named `live-image-amd64.hybrid.iso`. Write this to a DVD or a flash drive.

Installing the system
=====================

Booting up the installer
------------------------
1. Insert installation media and boot from it
2. Select "Start installer" from the boot menu
   ![VirtualBox_Xtra-PC Ultra custom_12_11_2022_00_18_38](https://user-images.githubusercontent.com/2154355/201465683-3a4415a2-2a94-43ee-8194-ef6bea2ca5d8.png)
3. Insert your target flash drive
4. Wait for installer initialization and network setup

Partitioning the drive
----------------------
6. Hit continue until the "Partition disks" screen
7. Select "Guided - use entire disk"
   ![VirtualBox_Xtra-PC Ultra custom_12_11_2022_01_31_56](https://user-images.githubusercontent.com/2154355/201466098-cd534a28-e934-4f44-899b-764b50af3238.png)
8. Select the flash drive
9. Select "All files in one partition (recommended for new users)"

Create Windows shared partition
-------------------------------
10. Select partiton #2
11. Select "Delete the partition"
12. Delete partition #3 in a similar way (we want to keep partitions in order after we're done)
13. Select the free space at the end
    ![VirtualBox_Xtra-PC Ultra custom_12_11_2022_01_32_26](https://user-images.githubusercontent.com/2154355/201466113-a889043d-2191-445b-84da-624553c8dd16.png)
14. Select "Create a new partition"
15. Enter `325 MB` for 16GB drive, or `38 GB` for 64GB drive
16. Select "Beginning"
17. Select "Use as:"
18. Select "FAT32 file system"
19. Select "Mount point:"
20. Select "Enter manually"
21. Enter `/data`
22. Select "Done setting up the partition"
    ![VirtualBox_Xtra-PC Ultra custom_12_11_2022_01_33_07](https://user-images.githubusercontent.com/2154355/201466133-065e1879-786c-48dd-8590-048c213ff449.png)

Finish partitioning
-------------------

23. Select the free space at the end
24. Select "Automatically partition the free space"
25. Select "All files in one partition (recommended for new users)"
26. Select "Finish partitioning and write changes to disk"
    ![VirtualBox_Xtra-PC Ultra custom_12_11_2022_01_33_25](https://user-images.githubusercontent.com/2154355/201466148-8f2918a3-c594-4c93-b276-cd53dba173d1.png)
27. Select "Yes"

Install system
--------------
28. Wait for system to install
29. Configure network mirror to your liking (default settings are OK)
30. When prompted about new version of /etc/default/grub, select "keep the local version currently installed"
    ![VirtualBox_Xtra-PC Ultra custom_12_11_2022_01_38_08](https://user-images.githubusercontent.com/2154355/201466252-0af82114-82f0-4a38-8393-692c91992b7c.png)


Finish installation
-------------------
31. Remove installation media when prompted, and press Continue
    ![VirtualBox_Xtra-PC Ultra custom_12_11_2022_01_38_43](https://user-images.githubusercontent.com/2154355/201466258-a734e9c4-d531-4668-a6be-83ace3ce4347.png)
32. You can unplug your target drive after the installer reboots
