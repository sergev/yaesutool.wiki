# Yaesu FT-60R #
You can use yaesutool for programming the Yaesu FT-60 handheld transceiver.

[![](https://raw.githubusercontent.com/wiki/sergev/yaesutool/files/ft-60r.jpg)](http://www.yaesu.com/indexVS.cfm?cmd=DisplayProducts&ProdCatID=111&encProdID=6EC43B29CEF0EC2B4E19BB7371688B7F&DivisionID=65&isArchived=0)[![](https://raw.githubusercontent.com/wiki/sergev/yaesutool//files/cable-ft-60r.jpg)](http://www.ebay.com/itm/RIB-less-USB-Programming-Cable-for-Yaesu-Vertex-FT-60R-VX-6E-VX-6R-VX-7E-VX-7R-/400450667709)

  * [Example of configuration file](https://github.com/sergev/yaesutool/blob/master/examples/ft-60r-sunnyvale.conf).
  * [Programming cable](http://www.ebay.com/itm/RIB-less-USB-Programming-Cable-for-Yaesu-Vertex-FT-60R-VX-6E-VX-6R-VX-7E-VX-7R-/400450667709) for FT-60R on Ebay.com.
  * Description of [FT-60R on manufacturer's site](http://www.yaesu.com/indexVS.cfm?cmd=DisplayProducts&ProdCatID=111&encProdID=6EC43B29CEF0EC2B4E19BB7371688B7F&DivisionID=65&isArchived=0).
  * Reviews of FT-60R [on EHam.net](http://www.eham.net/reviews/detail/4286).

# How to read configuration from the handheld #

Switch off the handheld. Connect the handheld to USB port of your computer via the programming cable. For the operating system it will appear as a virtual serial port, like COM5 (on Windows), /dev/ttyUSB0 (on Linux) or /dev/tty.usbserial (on Mac).

(1) Start the yaesutool utility with one parameter - name of the serial port. It will detect the programming cable and suspend waiting for the data:
```
C:\> yaesutool COM5
Connect to COM5.
Detected Yaesu FT-60R.
Read device: please follow the procedure.

1. Power Off the FT60.
2. Hold down the MONI switch and Power On the FT60.
3. Rotate the right DIAL knob to select F8 CLONE.
4. Briefly press the [F/W] key. The display should go blank then show CLONE.
5. Press and hold the PTT switch until the radio starts to send.
-- Or enter ^C to abort the memory read.

Waiting for data... _
```

(2) Hold down the MONI switch and power on the handheld.

(3) Rotate the right DIAL knob to select F8 CLONE.

(4) Briefly press the [F/W] key. The display should go blank then show CLONE.

(5) Press and hold the PTT switch until the radio starts to send. You will see "-- -- TX -- --" on the display. In 30 seconds the yaesutool utility will get the data and save the configuration to device.img (binary) and device.conf (text) files.
```
Waiting for data... ############################ done.
Radio: Yaesu FT-60R
Close device.
Write image to file 'device.img'.
Print configuration to file 'device.conf'.
```

# How to program #

Create a configuration file for your handheld. You can use the file device.conf from the previous section as a starting point.

Switch off the handheld. Connect the handheld to USB port of your computer via the programming cable.

(1) Start the yaesutool utility with option '-c', name of the serial port, and name of your configuration file. It will detect the programming cable and suspend waiting for the data:
```
C:\> yaesutool -c COM5 myfile.conf
Connect to COM5.
Detected Yaesu FT-60R.
Read device: please follow the procedure.

1. Power Off the FT60.
2. Hold down the MONI switch and Power On the FT60.
3. Rotate the right DIAL knob to select F8 CLONE.
4. Briefly press the [F/W] key. The display should go blank then show CLONE.
5. Press and hold the PTT switch until the radio starts to send.
-- Or enter ^C to abort the memory read.

Waiting for data... _
```

(2) Hold down the MONI switch and power on the handheld.

(3) Rotate the right DIAL knob to select F8 CLONE.

(4) Briefly press the [F/W] key. The display should go blank then show CLONE.

(5) Press and hold the PTT switch until the radio starts to send. You will see "-- -- TX -- --" on the display. In 30 seconds the yaesutool utility will get the data and save the configuration to device.img (binary). Then, it will parse your configuration file and ask to switch the haldheld into clone receive mode:
```
Waiting for data... ############################ done.
Radio: Yaesu FT-60R
Write image to file 'backup.img'.
Read configuration from file 'myfile.conf'.
Write device: please follow the procedure.

1. Press the MONI switch until the radio starts to receive.
2. Press <Enter> to continue.
-- Or enter ^C to abort the memory write.

Press <Enter> to continue: _
```

(6) Press the MONI switch on the radio - you will see "-- -- RX -- --" on the display. Press `<Enter>` on the keyboard. The process will finish in 30 seconds:
```
Sending data... ############################ done.
Close device.
```

# Configuration File #

Configuration file for FT-60R contains three tables:
  * Memory channels
  * Home frequencies
  * PMS, or programmable memory scan

All three tables are optional, so you can omit any of them.

### Memory channels ###
Table of preprogrammed channels has 10 fields:
  1. Channel number: 1-1000
  1. Name: up to 6 characters, no spaces
  1. Receive frequency in MHz
  1. Transmit frequency or +/- offset in MHz
  1. Squelch tone for receive, or '-' to disable
  1. Squelch tone for transmit, or '-' to disable
  1. Transmit power: High, Mid, Low
  1. Modulation: Wide, Narrow, AM
  1. Scan mode: +, -, Pref
  1. List of banks 0..9, or '-' to disable

For example:
```
Channel Name    Receive  Transmit R-Squel T-Squel Power Modulation Scan Banks
    1   -       446.0000 +0          -       -    High  Wide       +    0123
    4   -       146.5200 +0          -       -    High  Wide       +    0123
    9   KPAO    135.2750 +0          -       -    Low   AM         -    -
   11   N6NFI   145.2300 -0.6        -    100.0   High  Wide       +    1
   46   WR6ABD  442.9000 +5          -    162.2   High  Wide       +    2
```

### Home frequencies ###
Table of home frequencies consists of 7 fields:
  1. Band: 144, 250, 350, 430 or, 850
  1. Receive frequency in MHz
  1. Transmit frequency or +/- offset in MHz
  1. Squelch tone for receive, or '-' to disable
  1. Squelch tone for transmit, or '-' to disable
  1. Transmit power: High, Mid, Low
  1. Modulation: Wide, Narrow, AM

For example:
```
Home    Receive  Transmit R-Squel T-Squel Power Modulation  # Comment
  144   146.5200 +0          -       -    High  Wide        # 2m calling frequency
  250   223.5000 +0          -       -    Low   Wide        # 1.25m calling frequency
  430   446.0000 +0          -       -    High  Wide        # 70cm calling frequency
  850   902.1000 +0          -       -    Low   Wide        # 33cm calling frequency
```

### PMS ###
PMS table defines a list of sub-band limits for customized band scanning. It has 3 fields:
  1. PMS pair number: 1-50
  1. Lower frequency in MHz
  1. Upper frequency in MHz

For example:
```
PMS     Lower    Upper      # Comment
    1   145.1000 145.5000   # 2m repeater outputs
    2   145.5000 145.6000   # 2m experimental
    3   146.4000 147.6000   # 2m simplex and repeater outputs
```

### Squelch tones ###
R-Squel and T-Squel columns define the receive and transmit squelch tones or codes.

| **Mode** | **Supported tones or codes** |
|:---------|:-----------------------------|
| **CTCSS** | 67.0 69.3 71.9 74.4 77.0 79.7 82.5 85.4 88.5 91.5 94.8 97.4 100.0 103.5 107.2 110.9 114.8 118.8 123.0 127.3 131.8 136.5 141.3 146.2 151.4 156.7 159.8 162.2 165.5 167.9 171.3 173.8 177.3 179.9 183.5 186.2 189.9 192.8 196.6 199.5 203.5 206.5 210.7 218.1 225.7 229.1 233.6 241.8 250.3 254.1 |
| **DCS** | D023 D025 D026 D031 D032 D036 D043 D047 D051 D053 D054 D065 D071 D072 D073 D074 D114 D115 D116 D122 D125 D131 D132 D134 D143 D145 D152 D155 D156 D162 D165 D172 D174 D205 D212 D223 D225 D226 D243 D244 D245 D246 D251 D252 D255 D261 D263 D265 D266 D271 D274 D306 D311 D315 D325 D331 D332 D343 D346 D351 D356 D364 D365 D371 D411 D412 D413 D423 D431 D432 D445 D446 D452 D454 D455 D462 D464 D465 D466 D503 D506 D516 D523 D526 D532 D546 D565 D606 D612 D624 D627 D631 D632 D654 D662 D664 D703 D712 D723 D731 D732 D734 D743 D754 |

For reverse CTCSS mode, use negative values, like "-100.0".
