# Raspberry Pi (RPI) Commands

## Shut down and rebbot Commands

Shutdown
```
sudo shutdown -h now
```

Shutdown with delay: shutdown in 20 minutes
```
sudo shutdown -h 20
```

Reboot
```
sudo shutdown -r now
```
or
```
sudo reboot
```

## Upgrade and update
Fetch the latest version of the package list
```
sudo apt-get update
```

Downloads and installs the updates for each outdate package and dependency
```
sudo apt-get upgrade
```

### More modern app
Fetch the latest version of the package list
```
sudo apt update
```

Downloads and installs the updates for each outdate package and dependency
```
sudo apt full-upgrade
```

### rpi-update
rpi-update is a command line application that will update your Raspberry Pi OS kernel and VideoCore firmware to the latest pre-release versions.
```
sudo rpi-update
```

### Rpi OS version

See the currently running version
```
cat /etc/os-release
```

Check the Raspbian version
```
hostnamectl
```

## Disk usage/size

Check the current size of the Raspberry Pi OS Install
```
df -h /
```

## I2C Commands
Commant to see all the connected devices
```
sudo i2cdetect -y 1
```

## Raspberry Pi config

Run Raspberry Pi Software Configration Tool (raspi-config)
```
sudo raspi-config
```

File location:
```
/boot/config.txt
```

Edit RPI config file:
```
sudo nano /boot/config.txt
```

## Access network Samba share disk

1. Install packages
   ```
   apt-get install  samba-common smbclient samba-common-bin smbclient  cifs-utils
   ```
2. Create a local directory and mount the remote share
    ```
    mkdir /mnt/shared_folder
    ```

    ```
    mount -t cifs //host_ip/shared_folder /mnt/shared_folder -o user=user,pass=password,dom=domainvers=2.0,rw,uid=pi,gid=pi
    ```
    or using credentials file `.smbcred` with the structure
    ```
    username=some_username
    password=some_password
    domain=some_domain
    ```

    ```
    mount -t cifs //server/share /mnt/abc -o credentials=/home/pi/.smbcred,vers=2.0,rw,uid=pi,gid=pi
    ```
3. Automount Network Shared Drive on Boot

    Modify one line of /etc/fstab
    ```
    sudo nano /etc/fstab
    ```

    At the end of the list, add a line with the following information, separated by tabs:
    ```
    //host_ip/shared_folder	/mnt/shared_folder	cifs	credentials=/home/pi/.smbcred,vers=2.0,rw,uid=pi,gid=pi	0	0
    ```
