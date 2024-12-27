# Docker

## Docker installation

More info [Install Docker Engine on Debian](https://docs.docker.com/engine/install/debian/)

1. Update and upgrade packages
   ```
    sudo apt update
    sudo apt upgrade
   ```
2. Install Docker to the Raspberry Pi
    
    - Download installation script
        ```
        curl -fsSL https://get.docker.com -o get-docker.sh
        ```
    - Execute the script
        ```
        sudo sh get-docker.sh
        ```
3. Add a Non-Root User to the Docker group
   
    By default, only users who have administrative privileges (root users) can run containers. If you are not logged in as the root, one option is to use the **sudo** prefix.

    Add the Pi user (the default user in Raspbian), use the command:
    ```
    sudo usermod -aG docker pi
    ```

    Check whether user is added
    ```
    groups pi
    ```

4. Reboot
   ```
   sudo reboot
   ```
5. Check Docker Version and Info
    
    Check the version of Docker

    ```
    docker version
    ```

    Display the Docker version along with some additional information.
    ```
    docker info
    ```
6. Enable the Docker system service to start your containers on boot 
    ```
    sudo systemctl enable docker
    ```

## Uninstall Docker

        ```
        sudo apt-get purge docker-ce docker-ce-cli containerd.io docker-compose-plugin docker-ce-rootless-extras
        ```