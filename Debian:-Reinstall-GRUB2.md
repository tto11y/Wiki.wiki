## Abstract
The following document describes a reinstallation of the GRUB bootloader. This may concern people who are using one disk for dual-boot where one partition runs on Windows and the other on Linux.
It may appear that extensive Updates of Windows override the systems MBR (Master Boot Record) or GPT (GUID Partion Table) in which the GRUB bootloader is located. Once these memory areas are changed, you probably won't be able to boot via GRUB anymore.

I'm using a laptop which supports dual-boot for about tow or three years until today. However, I stumbled about this problem several times. That's why I document the process, in case anyone tries to handle the same issues.

## Prerequisites
In order to solve this problem you need to prepare yourself with a bootable USB drive which contains Debian. Additionally, you have to configure the BIOS for booting from an external USB drive.

## Determine the Root-Partition
Before you boot from USB you must determine which partition of your disk contains the root-filesystem (/-filesystem). Therefore start your broken computer and wait until it enters the **GRUB rescue** interface.
Type **_ls_** and hit **ENTER** to list every available partition.

Older partitions may look like this: **(hd0,msdosN)**
* where N ... specifies the partition number

Newer partitions may look like this: **(hd0,gptN)** 
* where N ... specifies the partition number

To determine the right partition enter the following command for every partition:
* **_ls_ (hd0,gptN)**
One partition should output something like **"(hd0,gptN): Filesystem is ext/2/3/4"**

## Let's get this fixed

### 1. Enter Rescue Mode
When booting from USB there will be a menu displayed where several options are available.
* choose **Advanced Options**
Next select:
* **Graphical Rescue Mode**

### 2. Setup Rescue Mode
The next steps are pretty much the same as you would install Debian. These steps are listed subsequent:
* select installer language
* select location
* select keyboard layout
* specify hostname
* specify domain name (can be omitted)

### 3. Mount Root-Filesystem
Once you have setup the rescue mode you have to choose the disk partition determined earlier in which the root-filesystem should be mounted.

### 4. Mount /boot/efi
To reinstall GRUB you need to mount /boot/efi as well. Therefore the next prompted question must be confirmed by choosing **YES**.

### 5. Reinstall GRUB
The subsequent menu shows several options. Select **Reinstall GRUB bootloader**.

Afterwards you have to enter the location where GRUB should be installed. In most cases is installing to MBR the right decision.

### 6. Reboot
The installation has been successfully done, now you can reboot your system and eject the bootable USB drive.