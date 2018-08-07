# Yaesu VX-2R #
You can use yaesutool for programming the Yaesu VX-2R or VX-2E handheld transceiver.

[![](https://raw.githubusercontent.com/wiki/sergev/yaesutool/files/vx-2r.jpg)](http://www.yaesu.com/indexVS.cfm?cmd=DisplayProducts&ProdCatID=111&encProdID=B105846B6545D4F5CAD5E9DF18592F63&DivisionID=65&isArchived=0)[![](https://raw.githubusercontent.com/wiki/sergev/yaesutool/files/cable-ft-60r.jpg)](http://www.ebay.com/itm/RIB-less-USB-Programming-Cable-for-Yaesu-Vertex-FT-60R-VX-6E-VX-6R-VX-7E-VX-7R-/400450667709)

  * [Example of configuration file](https://github.com/sergev/yaesutool/blob/master/examples/vx2r-sunnyvale.conf).
  * [Programming cable](http://www.ebay.com/itm/RIB-less-USB-Programming-Cable-for-Yaesu-Vertex-FT-60R-VX-6E-VX-6R-VX-7E-VX-7R-/400450667709) for VX-2R on Ebay.com.
  * Description of [VX-2R on manufacturer's site](http://www.yaesu.com/indexVS.cfm?cmd=DisplayProducts&ProdCatID=111&encProdID=B105846B6545D4F5CAD5E9DF18592F63&DivisionID=65&isArchived=0).
  * Reviews of VX-2R [on EHam.net](https://www.eham.net/reviews/detail/3318).

# How to read configuration from the handheld #

Switch off the handheld. Connect the handheld to USB port of your computer via the programming cable. For the operating system it will appear as a virtual serial port, like COM5 (on Windows), /dev/ttyUSB0 (on Linux) or /dev/tty.usbserial (on Mac).

(1) Start the yaesutool utility with one parameter - name of the serial port. It will detect the programming cable and suspend waiting for the data:
```
C:\> yaesutool -t vx2 COM5
Radio: Yaesu VX-2
Connect to COM5 at 19200 baud.
Read device: please follow the procedure.

1. Power Off the VX-2.
2. Hold down the F/W key and Power On the VX-2.
   CLONE wil appear on the display.
3. Press the BAND key until the radio starts to send.
-- Or enter ^C to abort the memory read.

Waiting for data... ################################ done.
Close device.
Write image to file 'device.img'.
Print configuration to file 'device.conf'.
```

# How to program #

Create a configuration file for your handheld. You can use the file device.conf from the previous section as a starting point.

Switch off the handheld. Connect the handheld to USB port of your computer via the programming cable.

Start the yaesutool utility with option '-c', name of the serial port, and name of your configuration file. It will detect the programming cable and suspend waiting for the data. Follow instructions:
```
C:\> yaesutool -c -t vx2 COM5 myfile.conf
Radio: Yaesu VX-2
Connect to COM5 at 19200 baud.
Read device: please follow the procedure.

1. Power Off the VX-2.
2. Hold down the F/W key and Power On the VX-2.
   CLONE wil appear on the display.
3. Press the BAND key until the radio starts to send.
-- Or enter ^C to abort the memory read.

Waiting for data... ################################ done.
Write image to file 'backup.img'.
Read configuration from file 'vx2r-sunnyvale.conf'.
Write device: please follow the procedure.

1. Press the V/M key until the radio starts to receive.
   WAIT will appear on the display.
2. Press <Enter> to continue.
-- Or enter ^C to abort the memory write.

Press <Enter> to continue:
Sending data... ################################ done.
Close device.

```

# Configuration File #

Configuration file for VX-2R contains four tables:
  * Memory channels
  * VFO frequencies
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
  1. Transmit power: High, Low
  1. Modulation: FM, AM, WFM, NFM, Auto
  1. Scan mode: +, -, Only

For example:
```
Channel Name    Receive  Transmit R-Squel T-Squel Power Modulation Scan
    1   -       446.000  +0          -       -    High  FM         +
    4   -       146.520  +0          -       -    High  FM         +
    9   KPAO    135.275   -          -       -    Low   AM         -
   21   N6NFI   145.230  -0.6        -    100.0   High  FM         +
   46   WR6ABD  442.900  +5          -    162.2   High  FM         Only
```

### Home frequencies ###
Table of home frequencies consists of 7 fields:
  1. Band number: 1-11
  1. Receive frequency in MHz
  1. Transmit frequency or +/- offset in MHz
  1. Squelch tone for receive, or '-' to disable
  1. Squelch tone for transmit, or '-' to disable
  1. Transmit power: High, Low
  1. Modulation: FM, AM, WFM, NFM, Auto
  1. Frequency dial step in KHz: 5, 9, 10, 12.5, 15, 20, 25, 50, 100

For example:
```
Home    Receive  Transmit R-Squel T-Squel Power Mod   Step
   1      0.810   -          -       -    -     AM    10    # MW broadcast band: Open channel
   2     10.000   -          -       -    -     AM    5     # SW broadcast band: WWV time signals
   3     52.525   -          -       -    -     FM    5     # 6m calling frequency
   4     88.500   -          -       -    -     WFM   100   # FM broadcast band: KQED
   5    119.550   -          -       -    -     AM    25    # Air band: Moffet Field
   6    146.520  +0          -       -    High  FM    12.5  # 2m calling frequency
   7    174.000   -          -       -    -     WFM   50    # VHF TV band
   8    223.500   -          -       -    -     FM    12.5  # 1.25m calling frequency
   9    446.000  +0          -       -    High  FM    25    # 70cm calling frequency
  10    470.000   -          -       -    -     WFM   50    # UHF TV band
  11    902.100   -          -       -    -     FM    12.5  # 33cm calling frequency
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
