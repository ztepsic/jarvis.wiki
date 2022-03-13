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


