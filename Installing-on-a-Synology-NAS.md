1. Have your web ui for the synology nas open.

2. Open `file station` and go to your docker container folder.

3. Now open an ssh connection to your nas.

    ```bash
    ssh pi@raspberrypi.local
    ```
4. Add your current user to the docker group.

    ```bash
    sudo synogroup --add docker <your-user-id>
    ```

    ```bash
    sudo chgrp docker /var/run/docker.sock
    ```

5. Navigate to the docker folder on your terminal.

    ```bash
    cd /example_volume/example_docker_folder
    ```

6. Clone this repository.

    ```bash
    git clone https://github.com/JDsnyke/crypto.git
    ```

7. 