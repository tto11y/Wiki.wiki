## Abstract
Following the reinstallation of a GRUB bootloader is described. This may concern people who are using one disk for dual-boot where one partition runs on Windows and the other on Linux.
It may appear that extensive Updates of Windows override the systems MBR (Master Boot Record) or GPT (GUID Partion Table) in which the GRUB bootloader is located. Once these memory areas are changed, you probably won't be able to boot via GRUB anymore.

I'm using a laptop which supports dual-boot for about tow or three years until today. However, I stumbled about this problem several times. That's why I document the process, in case anyone tries to handle the same issues.

