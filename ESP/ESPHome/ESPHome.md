# ESPHome

[ESPHome](https://esphome.io/) is a system to control your microcontrollers by simple yet powerful configuration files and control them remotely through Home Automation systems.

## ESPHome Command line

- Creating a project:

```sh
esphome wizard livingroom.yaml
```

- Compiling and uploading to device

```sh
esphome run livingroom.yaml
```

### Windows and exposing COM ports to Docker

- Install [usbipd-win](https://github.com/dorssel/usbipd-win/releases/), Windows software for sharing locally connected USB devices to other machines, including Hyper-V guests and WSL 2.
  - [WSL Support](https://github.com/dorssel/usbipd-win/wiki/WSL-support)
- In **Command prompt** with **administrator privileges**

  - Share device with USBIP clients (**_Sharing a device is persistent; it survives reboots._**)

    - List all USB devices connected to Windows
      ```sh
      > usbipd list
      BUSID  DEVICE                                      STATE
      1-7    USB Input Device                            Not shared
      4-4    STMicroelectronics STLink dongle, STMic...  Not shared
      5-2    Surface Ethernet Adapter                    Not shared
      ```
    - Share device, allowing it to be attached to WSL

      ```sh
      > usbipd bind --busid 4-4
      ```

    - Verify that the device is shared
      ```sh
      > usbipd list
      BUSID  DEVICE                                      STATE
      1-7    USB Input Device                            Not shared
      4-4    STMicroelectronics STLink dongle, STMic...  Shared
      5-2    Surface Ethernet Adapter                    Not shared
      ```

  - Attach USB device to WSL (**As long as the device is attached to WSL, it cannot be used by Windows**)
    - Attach
      ```sh
      > usbipd attach --wsl --busid 4-4
      ```
    - Verify that the device is attached
      ```sh
      > usbipd list
      BUSID  DEVICE                                      STATE
      1-7    USB Input Device                            Not shared
      4-4    STMicroelectronics STLink dongle, STMic...  Attached
      5-2    Surface Ethernet Adapter                    Not shared
      ```

- **In WSL**

  - List attached USB devices
    ```sh
    $ lsusb
    Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
    Bus 001 Device 002: ID 0483:374b STMicroelectronics ST-LINK/V2.1
    Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
    ```
  - Verify the kernel recognizes the device - lok for entries related to a new USB device being plugged in.
    ```sh
    $ dmesg | grep usb
    ```
    - If you see the device mentioned but no ttyUSB assignment, the kernel might lack the driver for the CP210x or CH340.
      - **Manually load the CP210x Driver**
        - try loading the driver manually
          ```sh
          $ sudo modprobe cp210x
          ```
        - After loading, unplug and reconnect the device. Then check again for the device node:
          ```sh
          $ dmesg | grep ttyUSB
          ```
      - **Manually load the CH340 Driver**
        - try loading the driver manually
          ```sh
          $ sudo modprobe ch341
          ```
        - After loading, unplug and reconnect the device. Then check again for the device node:
          ```sh
          $ dmesg | grep ttyUSB
          ```
  - In **Command prompt** with **administrator privileges**

    - Detach a device from WSL. Once detached, the device can be used by Windows again. The device will also be detached when it is unplugged or when WSL is restarted.

      ```sh
      > usbipd detach --busid 4-4

      > usbipd list
      BUSID  DEVICE                                      STATE
      1-7    USB Input Device                            Not shared
      4-4    STMicroelectronics STLink dongle, STMic...  Shared
      5-2    Surface Ethernet Adapter                    Not shared
      ```

    - Unshare device from `usbipd`

      ```sh
      > usbipd unbind --busid 4-4

      > usbipd list
      BUSID  DEVICE                                      STATE
      1-7    USB Input Device                            Not shared
      4-4    STMicroelectronics STLink dongle, STMic...  Not shared
      5-2    Surface Ethernet Adapter                    Not shared
      ```
