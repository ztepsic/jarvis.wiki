# Raspberry Pi (RPI) - Real-Time Clock (RTC)

## RTC DS3231 - 3.3V/5V High Precision RTC Real Time Clock Module Arduino Raspberry Pi

| DS3231   | RPI GPIO    |
| -------- | ----------- |
| P1 (3V3) | P1 (3V3)    |
| P2 (SDA) | P3 (SDA)    |
| P3 (SCL) | P5 (SCL)    |
| P4 (NC)  | P7 (GPCLK0) |
| P5 (GND) | (P9) (GND)  |

![RTC DS3231 plugged in on RPI](./img/RTC_DS3231_01.jpg) <br />
[[img/RTC_DS3231_01.jpg]]

![RTC DS3231 1](./img/RTC_DS3231_02.webp)
[[img/RTC_DS3231_02.webp]]

![RTC DS3231 2](./img/RTC_DS3231_03.webp)
[[img/RTC_DS3231_03.webp]]

### Installation on Raspberry Pi OS

1. Enable I2C
   * Run Raspberry Pi Software Configration Tool (raspi-config)
     ```
     sudo raspi-config
     ```
   * Go to
     ```
     Interfacing Options > I2C > Enable
     ```
   * Reboot
     ```
     sudo reboot
     ```
3. Insert DS3231 module on RPI following correct pins order while RPI is switched off
4. Add device tree overlay
   * Edit RPI config file 
     ```
     sudo nano /boot/config.txt
     ```
   * Add below text to the end of the file
     ```
     dtoverlay=i2c-rtc,ds3231
     ```
    * Save the file and reboot
      ```
      sudo reboot
      ```
    * Check if device is detected (you need to see UU)
      ```
      sudo i2cdetect -y 1
      ```
 1. Disable "fake hwclock" wich interferes with the 'real' clock
    ```
    sudo apt-get -y remove fake-hwclock
    sudo update-rc.d -f fake-hwclock remove
    sudo systemctl disable fake-hwclock
    ```
 2. Start original 'hardware clock'
    * Edit hwclock-set
      ```
      sudo nano /lib/udev/hwclock-set
      ```
    * Put in comments the following lines
      ```
      #if [ -e /run/systemd/system ] ; then
      # exit 0
      #fi
      ```
    * Put in comments the following lines if exists
      ```
      /sbin/hwclock --rtc=$dev --systz --badyear

      /sbin/hwclock --rtc=$dev --systz
      ```
 3. Sync time from Pi to RTC
    * Set the RPI system time to Internet time
      ```
      sudo nptd -g -q
      ```
    * Check the system time
      ```
      date
      ```
    * Check the date and time of the RTC
      ```
      sudo hwclock -r
      ```
    * Write the system time to the RTC
      ```
      sudo hwclock -w
      ```
    * Set the system time from the RTC
      ```
      sudo hwclock -s
      ```

