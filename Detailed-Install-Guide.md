1. Flash and install your choice of 64bit linux distro.

2. Remotely ssh into your server.

    ```bash
    ssh pi@raspberrypi.local
    ```

3. Make sure your external hard disk / ssd is ready.

   - Confirm device name.

        ```bash
        sudo fdisk -l
        ```

   - Edit partitions with device name.

        ```bash
        sudo fdisk /dev/sda1
        ```

    - Install support for other file systems (optional).

        ```bash
        sudo apt install exfat-fuse nfs-3g
        ```

    - Create file system.

        ```bash        
        sudo mkfs.ext4 /dev/sda1
        ```

    - Run smart test if it is a SSD (optional).

        ```bash
        sudo smartctl -a -t short /dev/sda
        ```

    - Create mount point.

        ```bash
        sudo mkdir /media/usb
        ```

    - Mount the drive.

        ```bash
        sudo mount /dev/sda1 /media/usb
        ```

    - Get device partition UUID.

        ```bash
        sudo blkid
        ```

    - Edit fstab file.

        ```bash
        sudo nano /etc/fstab
        ```

    - Add value to file similar to following

        ```
        PARTUUID=youridnumber /media/usb ext4 defaults,auto,users,rw,nofail 0 2
        ```

4. Add and edit permissions

    ```bash
    sudo chown -R 1000:1000 /media/usb
    ```

    ```bash
    chmod -R 770 /media/usb
    ```

5. Go to the mounted drive and create a folder for your docker containers.

    ```bash
    cd /media/usb
    ```

    ```bash
    mkdir example_docker_folder
    ```

6. Double check folder permissions - if there is an issue, return edited commands from `step 4`.

    ```bash
    ls -l
    ```

7. WIP
