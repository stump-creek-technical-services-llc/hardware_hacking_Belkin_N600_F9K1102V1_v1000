# Belkin N600 DB Wireless N+ Router, Model F9K1102v1, v1000

I take it that DB means dual band.

![case_front.jpg](photos/case_front.jpg)

![case_side.jpg](photos/case_side.jpg)

![case_rear.jpg](photos/case_rear.jpg)

## Checklist

- [x] Reference materials
    - [x] Manufacturer docs
    - [n/a] Firmware updates
    - [n/a] OpenWRT support
    - [x] Pinouts
- [x] Factory reset
- [x] External documentation
- [x] Case opened
- [x] Internal documentation
- [x] Dumped ROM .reset
- [ ] Extracted FW parts, inspected
- [ ] Factory reset with boot
- [ ] Dumped ROM regular
- [ ] Booted (`screen -L -Logfile "${GIT_DIR}/log/console.log" /`)
- [ ] Root shell
- [ ] Pull stats
    - [ ] `uname -a`
    - [ ] `busybox --help`
    - [ ] `cat /proc/mtd`

## Critical Info

![case_bottom_label.jpg](photos/case_bottom_label.jpg)

```text
Network Name (SSID): belkin.896
Password: 8e9796aa
Security Type: WPA/WPA2
LAN/WLAN MAC: 08863B09C896
Serial#: 121112G5105307
WAN MAC: 08863B09C897
PIN code: 49548235
ver. 1000

Input Voltage: 12 VDC: 1 A -@+
```

## Reference material:

* [User Manual](https://s3.belkin.com/support/dl/MAN_F9K1102_8820-00777_RevA02_N600.pdf)
* Firmware update: n/a
* OpenWRT: n/a

## Inside

The opening wasn't obvious.
I wound up breaking off the grey trim around the centerline.
I think there were four phillips-head screws hiding under it.

Another screw was holding the foot on.

![case_inside_left.jpg](photos/case_inside_left.jpg)

### Boards

One board.

#### Mainboard

![board_mainboard_top_1.jpg](photos/board_mainboard_top_1.jpg)

![board_mainboard_bottom_1.jpg](photos/board_mainboard_bottom_1.jpg)

![board_mainboard_top_2.jpg](photos/board_mainboard_top_2.jpg)

![board_mainboard_top_3.jpg](photos/board_mainboard_top_3.jpg)

### Chips

#### Broadcom BCM5358UB0KFBG MIPS SoC 

![chip_Broadcom_BCM5358UB0KFBG.jpg](photos/chip_Broadcom_BCM5358UB0KFBG.jpg)

Google:

* Networking: It is a dual-stream 2.4 GHz IEEE 802.11n wireless router solution.
* Integrated Components: The SoC includes a built-in CPU, a Media Access Controller (MAC), a Baseband processor, and a Radio.
* Connectivity: It features a five-port Fast Ethernet switch and an integrated USB 2.0 host port, which allows your router to support storage and print server functions.
* MIPS32 74K series processor core

#### Broadcom BCM43236KMLG WiFi SoC

![chip_Broadcom_BCM43236KMLG.jpg](photos/chip_Broadcom_BCM43236KMLG.jpg)

Google:

* ARM Cortex-M3 core
* 256 KB of ROM
* 448 KB of RAM

#### EtronTech EM6AB160TSC-5G 512 Mib DDR-400 SDRAM

![chip_EtronTech_DDR_SDRAM_EM6AB160TSC-5G.jpg](photos/chip_EtronTech_DDR_SDRAM_EM6AB160TSC-5G.jpg)

```text
512 Mib = 64 MiB
```

#### Macronix MX25L6406E 64 Mib SPI NOR Flash ROM

![chip_Macronix_MX25L6406E.jpg](photos/chip_Macronix_MX25L6406E.jpg)

```text
64 Mib = 8 MiB
Interface: SPI
Voltage: 2.7V to 3.6V (standard 3.3V operation).
Architecture: Serial NOR Flash. 
```

### Connectors

#### J3 UART

Look at that, a _populated_ UART header!

| Pin | Function    |
|-----|-------------|
| 1   | VCC (+3.3V) |
| 2   | TX          |
| 3   | RX          |
| 4   | GND         |

115200,8,N,1

Google anecdote:

> Interrupting Boot: You can often reach the CFE bootloader prompt by pressing Ctrl+C or the Spacebar repeatedly immediately after powering on the device.

I'll have to try that.

#### J2 MIPS 2.6 EJTAG

Standard MIPS 2.6 EJTAG

| Pin | Signal | Description                                                                                            |
|-----|--------|--------------------------------------------------------------------------------------------------------|
| 1   | nTRST  | Test Reset (Optional)                                                                                  |
| 2   | GND    | Ground                                                                                                 |
| 3   | TDI    | Test Data In                                                                                           |
| 4   | GND    | Ground                                                                                                 |
| 5   | TDO    | Test Data Out                                                                                          |
| 6   | GND    | Ground                                                                                                 |
| 7   | TMS    | Test Mode Select                                                                                       |
| 8   | GND    | Ground                                                                                                 |
| 9   | TCK    | Test Clock                                                                                             |
| 10  | GND    | Ground                                                                                                 |
| 11  | NC     | Not connected (typically) BUT, [jtagtest.com](http://www.jtagtest.com/pinouts/ejtag) says it's `nSRST` |
| 12  | NC     | Not connected (typically)                                                                              |
| 13  | NC     | Not connected (typically) BUT, [jtagtest.com](http://www.jtagtest.com/pinouts/ejtag) says it's `DINT`  |
| 14  | VCC    | Reference voltage                                                                                      |


#### P88 Unpopulated USB 2.0 Header

Peripheral to the BCM5358.

Might require passive components to activate.

### Firmware

Stored but not analyzed.

### Conclusion: Success

This device is super hackable.

I held down the reset button while powering it on,
and it went into CFE mode.
If I read it correctly, one of the options was to dump memory to TFTP file.
That looks like an interesting option.

Root console was easy.
Just boot it up with the UART attached, and there it is.

I would like to explore JTAG further,
and this board looks like a good option.
But not right now.
