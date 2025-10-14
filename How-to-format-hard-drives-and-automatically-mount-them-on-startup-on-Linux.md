# Creating an NTFS file system (the standard type for Windows)

Run the following to determine the path for the disk.
```bash
sudo fdisk -l
```
Try to figure out which disk is which based on the size. **I recommend unplugging other hard drives so it is easier to figure out which one is which and you don't accidentally wipe the wrong drive.** The path should look something like /dev/sda. Note that manufacturers label disks using a different definition of 1 TB than your computer uses. The computer is actually using a unit called a Tebibyte (TiB) where 1 TiB =1.0995 TB. 1 TB = 10^9 bytes. 1 TiB = 2^40 bytes.

Then run:
```bash
sudo fdisk /dev/sda #replace "sda" with whatever path you found in the previous step
```

Press `g` to create an empty gpt partition table.

Press `n` to create a new partition and press enter a few times to accept the defaults.

Then press `l` to list the partition types and scroll down to find `Microsoft data basic`. Note the number at the start of the line.

Then type `t` and enter that number. For me it was `11`.

Then press `w` to write the new partition table to the drive.

Then run `sudo fdisk -l` again to see the name of the new partition.

Then run 
```bash
sudo mkfs.ntfs --fast --label my-disk-name /dev/sda1 #replace "sda1" with correct name of partition
```

# To Create an ext4 file system (the Linux standard)

Run the following to determine the path for the disk.
```bash
sudo fdisk -l
```

Try to figure out which disk is which based on the size. **I recommend unplugging other hard drives so it is easier to figure out which one is which and you don't accidentally wipe the wrong drive.** The path should look something like /dev/sda. Note that manufacturers label disks using a different definition of 1 TB than your computer uses. The computer is actually using a unit called a Tebibyte (TiB) where 1 TiB =1.0995 TB. 1 TB = 10^9 bytes. 1 TiB = 2^40 bytes.

Then run:
```bash
sudo fdisk /dev/sda #replace "sda" with whatever path you found in the previous step
```

Then press `g` to create an empty gpt partition table

Then press `n` to create a new partition and press enter a few times to accept the defaults. You shouldn’t need to use the t command because the default should be ext4 (linux filesystem)

Then press `w` to write the new partition table to the drive

Then run `sudo fdisk -l` again to see the name of the new partition. It should be something like "sda1"

Then run the following to create the filesystem

```bash
sudo mkfs.ext4 /dev/sda1 #Replace "sda1" with the correct partition name determined in the previous step
```

# Automatically mound hard drive on startup at a particular location
Run `sudo blkid` and find the series of characters listed as UUID for the partition.
Run `sudo vi /etc/fstab` and add the following line to the bottom:
```console
UUID=your_drive_uuid /media/MyBackupDrive <filesystem_type> defaults 0 0
```
For instance, if it is an ext4 filesystem, write `ext4` in place of `<filesystem_type>`

