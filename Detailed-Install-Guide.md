1. Flash and install your choice of 64bit linux distro.

2. Remotely ssh into your server.

3. Make sure your external hard disk / ssd is ready.

    - Confirm device name `sudo fdisk -l`
    - Edit partitions with device name `sudo fdisk /dev/sda1`
    - Install support for other file systems (optional) `sudo apt install exfat-fuse nfs-3g`
    - Create file system `sudo mkfs.ext4 /dev/sda1`
    - Create mount point `sudo mkdir /media/usb`
    - Mount the drive `sudo mount /dev/sda1 /media/usb`
    - Get device partition UUID `sudo blkid`
    - Edit fstab file `sudo nano /etc/fstab`
    - Add value to file similar to following `PARTUUID=youridnumber /media/usb ext4 defaults,auto,users,rw,nofail 0 0`
    - Reload systemctl as needed `sudo systemctl daemon-reload`
