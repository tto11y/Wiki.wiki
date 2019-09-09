## Abstract
This page concerns the Logical Volume Manager (LVM) which is used for partioning physical disks. LVMs are most commonly used by Unix/Linux systems.

## LVM Storage Management Structures
LVM uses layers for physical storage devices, in order to increase the level of abstraction. Following the most primitive layers are listed.

### Physical Volumes
* LVM utility prefix: pv
#### Short Description:
Physical volumes are usually regular storage devices (SSD, HDD, etc.). LVM adds a header to each physical volume to allocate it for management.

### Volume Groups
* LVM utility prefix: vg
#### Short Description:
LVM puts several physical volumes together in so-called storage pools. These pools operate as one logical device, which has a combined storage capacity of each physical volume.

### Logical Volumes
* LVM utility prefix: lv (generic LVM utilities might begin with lvm)
#### Short Description:
A volume group can be sliced up into any number of logical volumes. Logical Volumes can be compared to logical partitions of a physical disk. Furthermore, logical volumes appear to be much more flexible than logical partitions.
Most of the time users and applications will interact with logical volumes.

### Extents
In volume groups each physical volume is segmented in so-called extents. Each extent of a volume
group has the same size, regardless of how big each individual physical volume is.

Extents on physical volumes are called physical extents.
Extents on logical volumes are called logical extents.

Extent size represents the smallest amount of space to be allocated.
Logical volumes can easily be shrunk or expanded by adding or removing logical extents.

## LVM Terminal Commands - Ubuntu
**pvs**
* physical volume show; lists every available physical volume


**pvcreate** /dev/'drive'
* creates a physical volume of 'drive' which is located in folder /dev/


**pvresize** /dev/'drive'
* resizes physical volume of 'drive' which is located in folder /dev/

**vgs**
* volume group show; lists every existing volume group

**vgcreate** -s 'extentSize' 'VolumeGroupName' /dev/'drive1' /dev/'drive2' /dev/'driveN'
* creates a volume group called 'VolumeGroupName' of listed drives which is segmented into blocks of 'extentSize'

**lvs**
* logical volume show; lists every existing logical volume

**lvcreate** -L 'LogicalVolumeSize'G/M -n 'LogicalVolumeName' 'VolumeGroup'
* creates a logical volume called 'LogicalVolumeName' of volume group 'VolumeGroup' which has a size/length of 'LogicalVolumeSize'
* G ... gigabyte GB
* M ... megabyte MB

**lvresize** -L 'size'G/M 'VolumeGroup'/'LogicalVolume'
* resizes logical volume 'LogicalVolume' out of volume group 'VolumeGroup' to it's dedicated size/length 'size'
* G ... gigabyte GB
* M ... megabyte MB

**lvextend** -l+100%FREE /dev/'VolumeGroup'/'LogicalVolume'
* extends logical volume 'LogicalVolume' of volume group 'VolumeGroup' to it's maximum (uses 100% of FREE space)

**lvcreate** -L 'LogicalVolumeSize'G/M -s -n 'LogicalVolumeBackup/Snapshot' /dev/'VolumeGroup'/'LogicalVolume'
* creates a backup/snapshot of 'LogicalVolume'
* G ... gigabyte GB
* M ... megabyte MB

**lvcreate** -L 'LogicalVolumeSize'G -s -n 'LogicalVolumeSnapshotName' /dev/'VolumeGroup'/'LogicalVolume'
* creates a backup/snapshot of 'LogicalVolume' of volume group 'VolumeGroup' called 'LogicalVolumeSnapshotName'
* while creating this backup/snapshot any additional write to the filesystem will be backed up as well

Use the subsequent link for more information:
https://www.digitalocean.com/community/tutorials/how-to-use-lvm-to-manage-storage-devices-on-ubuntu-16-04
