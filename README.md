# PCRD - PCR-1000 Control Software for Linux/UNIX

![PCR-1000 Radio](docs/pcr1000.jpg)

## PCRD PCR-1000 Control Daemon / Command Line Interface

**For Linux, Solaris, FreeBSD (and other UNIX systems)**

**Updated 06-29-99 -- Release Version 0.10**

---

## What is PCRD?

A command line program with daemon mode support for controlling an Icom PCR-1000 Wide Band Receiver connected to systems running Linux, Solaris, FreeBSD, or other UNIX variants with an RS-232 serial port.

## Where is the Source Code?

[Available here](https://github.com/CRCinAU/pcrd/blob/master/pcrd.c).

## Origin

This program evolved from work by sili@l0pht.com on a program called [pcr.c](http://www3.l0pht.com/~sili/pcr.html). The original functionality was expanded to include squelch support, IF shift control, and additional features.

## Does it Work?

Yes. The author uses it daily to control a basement-located PCR-1000 on both Linux systems and Sparc workstations without crashes or stability issues. However, this early release has rough areas that will be refined based on user feedback. Report issues to [pcrd@icmp.com](mailto:pcrd@icmp.com).

## Known Bugs

Possible bugs may exist in this early release. Report them to [pcrd@icmp.com](mailto:pcrd@icmp.com). Error checking remains incomplete for all command variations.

## Important Precautions

1. **BACKUP YOUR PCR-1000 EEPROM** using Windows/DOS programs. See the [PCR-1000 Resource Page](http://www.gcn.ou.edu/~jahern/home/pcr1000/).

2. Error checking is not exhaustive for all possible commands. While the author believes no radio damage is possible, users assume all responsibility. During development, many unintentional commands were sent without problems.

## Supported Radio Functions

Controls everyday radio functions but excludes:
- Optional DSP unit support
- Scanning mode (planned for future release)

## Control Methods

Two operational approaches exist:

### Command Line Mode
Sets up the radio with a command and exits. Similar to the original pcr.c program with added functionality.

### Daemon Mode
Runs in background, listening on a socket for remote connections via telnet or other programs. Default port is 5151 (configurable via `-C PORTNUMBER` option).

## Usage Examples

### Basic Command Format

```
./pcrd [-i] [-s <squelch>] [-v <volume>] [-d <device>] [-C port]
       [-A 0|1] [-N 0|1] [-S 0|1] [-I <if_shift>] <freq> <mode> <filter>
```

### Options

```
-b           = Daemon Mode (Background)
-C           = Use alternate socket port nnnnn
-X           = eXit (only in Daemon Mode)
-D <0-9>     = Set program debugging level
-R           = Suppress radio status reporting while looping
-C <nnnn>    = Use this port number for socket communications
-l           = Loop sending command to radio every 5 seconds
-i           = Initialize radio
-s <squelch> = Hex range from 00 to FF
-v <volume>  = Hex range from 00 to FF
-O           = Radio OFF
-d <port>    = Serial port. Default /dev/cua0
-A <0|1>     = Automatic Gain Control <Slow | Fast>
-N <0|1>     = Noise Blanker <Off | On>
-S <0|1>     = RF Attenuator <Off | On>
-I <00 - FF> = IF Shift 80 is Center
```

### Parameters

- **Freq**: 0.050 to 1300 MHz
- **Modes**: lsb, usb, am, cw, nfm, wfm
- **Filter**: 3, 6, 15, 50, 230 kHz

### Simple Examples

```bash
./pcrd 101.700 wfm 230
./pcrd 137.500 am 50
```

### Starting Daemon Mode

```bash
./pcrd -i -b -v 30 -s 40 153.785 nfm 15
./pcrd Starting in Daemon Mode as PID 1328
```

This initializes the radio (powers on), runs as daemon, sets volume to 0x30, squelch to 0x40, and tunes to 153.785 MHz (local police department) with Narrow Band FM and 15 kHz filter.

## Socket Mode Connection

Connect via telnet:

```
telnet dawg 5151
Connected to pcrd Version: 0.07 PID: 1328
Up for 315 Seconds
OK Reply: 4722 NG Reply: 0
ReplyCount: 14530 Squelch: I004 Signal: I100 Offset: I280
Freq: 153.785000 Mode: 05 Filter: 02
Command ->
```

Enter a frequency to change:

```
Command ->162.475
Connection closed by foreign host.
```

Default mode and filter persist unless specified. Change all parameters:

```
Command ->28.244 cw 3
```

## Status Reporting

The socket mode provides status information:

- **Uptime**: Seconds daemon has been running
- **OK Reply**: Count of successful radio commands (G000)
- **NG Reply**: Count of failed commands (G001)
- **ReplyCount**: Total serial reply packets received
- **Squelch**: I004 (closed) or I007 (open)
- **Signal**: I100 to I1FF (FF = strongest)
- **Offset** (NFM only):
  - I200 = Signal < Command Frequency
  - I280 = Signal == Command Frequency
  - I2FF = Signal > Command Frequency

### Mode Settings

| Code | Mode |
|------|------|
| 00 | LSB |
| 01 | USB |
| 02 | AM |
| 03 | CW |
| 04 | Not used |
| 05 | NFM |
| 06 | WFM |

### Filter Settings

| Code | Bandwidth | Modes |
|------|-----------|-------|
| 00 | 3 kHz (2.8 kHz) | CW, USB, LSB, AM |
| 01 | 6 kHz | CW, USB, LSB, AM, NFM |
| 02 | 15 kHz | AM, NFM |
| 03 | 50 kHz | AM, NFM, WFM |
| 04 | 230 kHz | WFM |

## Use Case: Remote Audio Streaming

The daemon enables integration with [Speak Freely for UNIX](http://www.fourmilab.ch/speakfree/unix/sfunix.html), an open-source streaming audio package. Connect the PCR-1000 line output to a Linux server's audio input, run sfmike and sfreflect to create a network audio reflector. Home network clients can listen with minimal bandwidth (~1 KB/s per client) on standard 10 Mbps Ethernet.

## Downloads

Build from source in this repository — see [pcrd.c](https://github.com/CRCinAU/pcrd/blob/master/pcrd.c) and the [Makefile](https://github.com/CRCinAU/pcrd/blob/master/Makefile). Releases are available on the [repository releases page](https://github.com/CRCinAU/pcrd/releases).

## Release Notes

View version history and changes in [pcrd_rel_notes.md](https://github.com/CRCinAU/pcrd/blob/master/docs/pcrd_rel_notes.md) to decide whether to upgrade.

---

For comments and suggestions, contact [pcrd@icmp.com](mailto:pcrd@icmp.com).

**Enjoy!**

Carl Walker
WA1RAJ
Hollis, NH
