1. Flash and install your choice of 64bit linux distro.

2. Remotely ssh into your server.

3. Make sure your external hard disk / ssd is ready.

    - Confirm device name `sudo fdisk -l`
    - Edit partitions with device name `sudo fdisk /dev/sda1`
    - Create file system `sudo mkfs.ext4 /dev/sda1`
    - Create mount point `sudo mkdir /media/usb`
    - Mount the drive `sudo mount /dev/sda1 /media/usb -o umask=000`