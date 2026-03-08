# ULX3S HDMI Tester

FPGA-based HDMI test tool for validating HDMI-to-USB-C converters,
built on the [ULX3S](https://radiona.org/ulx3s/) (Lattice ECP5).

## Overview

The ULX3S's GPDI (HDMI-compatible) output and open FPGA toolchain make it
ideal for generating deterministic test patterns, sweeping video modes, and
emulating display EDID profiles — all the things you need to exercise an
HDMI-to-Type-C converter thoroughly.

## Capabilities

### Test Pattern Generation (Source Mode)

The ULX3S acts as an HDMI source, driving known patterns into the converter
under test.

| Feature | Detail |
|---------|--------|
| Signal type | DVI/TMDS over GPDI (HDMI-compatible, no HDCP) |
| Serialization | DDR (2 bits/clk, 5x pixel clock) or SDR (1 bit/clk, 10x) |
| Color depth | 8-bit per channel RGB |
| Pixel clock | 25 – 150 MHz (DDR), configurable via ECP5 PLL |
| Timing | Parametric — resolution, refresh rate, blanking are all compile-time or runtime adjustable |

Supported and tested video modes:

| Resolution | Refresh | Pixel Clock | Status |
|------------|---------|-------------|--------|
| 640x480 | 60 Hz | 25 MHz | Stable |
| 720x576 | 50/60 Hz | 27 MHz | Stable |
| 800x600 | 60 Hz | 40 MHz | Stable |
| 1024x768 | 60 Hz | 65 MHz | Stable |
| 1280x720 | 60 Hz | 74 MHz | Stable |
| 1280x768 | 60 Hz | 80 MHz | Stable |
| 1280x1024 | 60 Hz | 108 MHz | Stable |
| 1920x1080 | 30 Hz | 74 MHz | Stable |
| 1920x1080 | 50 Hz | 135 MHz | Overclock (540 MHz PLL) |
| 1920x1080 | 60 Hz | 148.5 MHz | At ECP5 limits |

Custom timings (non-standard blanking, unusual refresh rates) are possible for
stress-testing converter tolerance.

### EDID Capture & Emulation (Sink Mode)

Capture EDID from real displays, then replay it so the converter sees exactly
the same capabilities as a specific monitor.

| Feature | Detail |
|---------|--------|
| EDID read | I2C master reads 256-byte EDID from a connected display via DDC |
| EDID store | Captured EDID stored in FPGA block RAM (or SPI flash for persistence) |
| EDID serve | I2C/DDC slave presents stored EDID when converter queries HPD |
| HPD control | `gpdi_hpd` directly controlled — can simulate hot-plug events |
| EDID library | Store multiple captured EDIDs, select via buttons or UART |

This lets you answer questions like:
- Does the converter correctly pass through a 4K display's EDID even though
  the source can only do 1080p?
- Does it handle extended CEA-861 blocks?
- What happens with an EDID that advertises only unusual modes?

### Hot-Plug & DDC Exerciser

| Feature | Detail |
|---------|--------|
| HPD toggle | Programmatic hot-plug assert/deassert with configurable timing |
| DDC stress | Rapid I2C transactions, NAK injection, clock stretching |
| CEC | `gpdi_cec` pin available for CEC bus testing |

### Audio (Future)

| Feature | Detail |
|---------|--------|
| SPDIF | 24-bit digital audio output via GPDI (requires HDMI audio InfoFrame addition) |
| Test tones | Sine waves at known frequencies for audio passthrough validation |

## Hardware

### Required

- ULX3S board (any ECP5 size; 25F+ recommended for 1080p modes)
  - v3.1.x boards recommended (v3.1.7 latest)
- HDMI cable (Type-A male to connect to converter under test)
- USB cable for JTAG programming (built-in FTDI)

### Optional

- Second HDMI cable + display for EDID capture
- External GPDI PMOD for simultaneous DVI input capture (differential termination)

### Pin Map (GPDI Connector, v3.1.x)

```
Signal        Pin    Type         Notes
─────────────────────────────────────────────────
gpdi_dp[0]    A16    LVCMOS33D    Blue +
gpdi_dn[0]    B16    LVCMOS33D    Blue -
gpdi_dp[1]    A14    LVCMOS33D    Green +
gpdi_dn[1]    C14    LVCMOS33D    Green -
gpdi_dp[2]    A12    LVCMOS33D    Red +
gpdi_dn[2]    A13    LVCMOS33D    Red -
gpdi_dp[3]    A17    LVCMOS33D    Clock +
gpdi_dn[3]    B18    LVCMOS33D    Clock -
gpdi_sda      B19    LVCMOS25     I2C data (DDC/EDID)
gpdi_scl      E12    LVCMOS25     I2C clock (DDC/EDID)
gpdi_hpd      B20    LVCMOS25     Hot-Plug Detect
gpdi_cec      A18    LVCMOS25     CEC bus
```

## Architecture

```
              ┌───────────────────┐
              │ Host PC           │
              │                   │
              │  picocom / Python │
              │  tools/           │
              └────────┬──────────┘
                       │ USB (FTDI: JTAG + UART)
                       │
┌──────────────────────┼──────────────────────────────────┐
│  ULX3S (ECP5)        │                                  │
│                      ▼                                  │
│  ┌──────────────────────────┐                           │
│  │ UART RX/TX (115200 8N1) │                           │
│  └────────────┬─────────────┘                           │
│               ▼                                         │
│  ┌──────────────────────────┐                           │
│  │ Command Parser           │                           │
│  │ (ASCII state machine)    │                           │
│  └──┬────┬────┬────┬────────┘                           │
│     │    │    │    │                                     │
│     ▼    │    │    ▼                                     │
│  ┌─────┐ │    │ ┌─────┐                                 │
│  │Mode │ │    │ │ HPD │─────────────────▶ gpdi_hpd      │
│  │Ctrl │ │    │ └─────┘                                 │
│  └──┬──┘ │    │                                         │
│     │    │    ▼                                          │
│     │    │ ┌──────────┐   ┌──────────┐                  │
│     │    │ │ I2C      │◀─▶│ EDID     │◀─▶ DDC (SDA/SCL)│
│     │    │ │ Master/  │   │ RAM      │                  │
│     │    │ │ Slave    │   │ (8 slots)│                  │
│     │    │ └──────────┘   └──────────┘                  │
│     │    ▼                                              │
│     │ ┌──────────┐                                      │
│     │ │ Pattern  │                                      │
│     │ │ Select   │                                      │
│     │ └────┬─────┘                                      │
│     ▼      ▼                                            │
│  ┌──────────────┐   ┌──────────┐   ┌────────┐          │
│  │ VGA Timing + │──▶│ VGA2DVID │──▶│ DDR    │──▶ GPDI ─┼──▶ HDMI
│  │ Pattern Gen  │   │ (TMDS)   │   │ Output │          │   Cable
│  └──────────────┘   └──────────┘   └────────┘          │
│                                                         │
└─────────────────────────────────────────────────────────┘
                                                     │
                                                     ▼
                                           ┌───────────────────┐
                                           │ HDMI to Type-C    │
                                           │ Converter (DUT)   │
                                           └───────────────────┘
```

## Test Scenarios

### Basic Video Output
1. Generate test pattern at target resolution
2. Feed through converter
3. Verify on host: correct resolution, no artifacts, stable sync

### Resolution Sweep
1. Cycle through all supported modes automatically
2. Verify converter negotiates each mode correctly
3. Log which modes pass/fail

### EDID Passthrough
1. Capture EDID from a known display
2. Program ULX3S to serve that EDID as a sink
3. Connect source → converter → ULX3S
4. Read what EDID the source actually received
5. Compare: did the converter faithfully pass it through?

### Hot-Plug Stress
1. Rapidly toggle HPD signal
2. Verify converter handles reconnection gracefully
3. Test various HPD timing profiles

### Edge Cases
- Non-standard blanking intervals
- Slightly out-of-spec pixel clocks
- Minimal vs. extended EDID blocks
- EDID with unusual CEA-861 extensions

## UART Console

Control is via a text console over the built-in FTDI USB serial port — the
same USB cable used for JTAG programming. 115200 baud, 8N1.

Connect with any serial terminal:

```sh
# Linux
picocom -b 115200 /dev/ttyUSB0

# macOS
screen /dev/tty.usbserial-* 115200

# or use the included host tool (see below)
python3 tools/hdmi-tester.py /dev/ttyUSB0
```

### Commands

#### Video Output

```
mode <resolution> [refresh]     Set video mode
                                e.g. "mode 1080p 60" or "mode 1280x720 50"
mode list                       List all available modes
mode sweep [delay_ms]           Cycle through all modes (default 3s each)
mode custom <x> <y> <hz>        Set arbitrary resolution/refresh

pattern <name>                  Select test pattern
                                colorbars | gradient | checkerboard |
                                solid <r> <g> <b> | white | count
pattern list                    List available patterns
```

#### EDID

```
edid read                       Read EDID from connected display (source mode)
                                and print parsed summary
edid dump                       Hex dump of raw EDID bytes
edid load <slot>                Load stored EDID into active emulation
edid save <slot> [name]         Save current EDID to slot (0-7)
edid slots                      List saved EDID profiles
edid serve <slot|off>           Serve stored EDID as DDC slave (sink mode)
edid inject <hex>               Load raw EDID bytes from hex string
```

#### Hot-Plug

```
hpd on                          Assert hot-plug detect
hpd off                         Deassert hot-plug detect
hpd toggle [count] [ms]         Toggle HPD with timing
                                e.g. "hpd toggle 10 100" = 10 toggles, 100ms each
hpd status                      Show current HPD state
```

#### Diagnostics

```
status                          Show current mode, pattern, EDID slot, HPD state
i2c scan                        Scan I2C bus for devices on DDC lines
clocks                          Show PLL configuration and actual pixel clock
```

### Host-Side Tool

A Python CLI (`tools/hdmi-tester.py`) wraps the UART console for scripted
test sequences:

```sh
# Run a full resolution sweep and log results
python3 tools/hdmi-tester.py /dev/ttyUSB0 sweep --log results.json

# Capture EDID from a display, save to slot 0
python3 tools/hdmi-tester.py /dev/ttyUSB0 edid capture --slot 0 --name "Dell U2723QE"

# Run automated test suite
python3 tools/hdmi-tester.py /dev/ttyUSB0 test-suite
```

### FPGA-Side Architecture

```
                    ┌─────────────────────────────────────┐
  FTDI USB ◀──────▶ │  UART RX/TX (115200 8N1)            │
  (same cable       │       │                              │
   as JTAG)         │       ▼                              │
                    │  ┌──────────┐                        │
                    │  │ Command  │──▶ Mode Register       │──▶ PLL + VGA Timing
                    │  │ Parser   │──▶ Pattern Register    │──▶ Pattern Generator
                    │  │          │──▶ EDID Slot Select    │──▶ I2C Master/Slave
                    │  │          │──▶ HPD Control         │──▶ gpdi_hpd
                    │  │          │◀── Status Readback     │
                    │  └──────────┘                        │
                    └─────────────────────────────────────┘
```

The command parser is a simple state machine in Verilog. It receives
newline-terminated ASCII commands from UART RX, dispatches to control
registers, and sends responses back via UART TX. No soft CPU needed —
keeping it lightweight and deterministic.

### FTDI UART Pins

```
Signal         Pin    Direction      Notes
──────────────────────────────────────────────
ftdi_rxd       L4     FPGA → PC     FPGA transmit
ftdi_txd       M1     PC → FPGA     FPGA receive
ftdi_nrts      M3     PC → FPGA     Flow control (optional)
ftdi_ndtr      N1     PC → FPGA     Flow control (optional)
ftdi_txden     L3     PC → FPGA     TX enable (optional)
```

## Limitations

- **DVI-level signaling only** — no HDMI 2.0, no HDCP, no AVI InfoFrames
  (sufficient for testing video transport; HDMI-specific metadata would need
  additional HDL work)
- **Max ~150 MHz pixel clock** — 1080p60 is the practical ceiling; 4K is not
  possible on ECP5
- **No on-board HDMI input** — DVI input capture requires an external
  differential PMOD for proper termination
- **3.3V LVCMOS I/O** — GPDI output is 3.3V pseudo-differential, not true
  TMDS levels (works fine with real displays and converters in practice)

## Building

Uses the open-source FPGA toolchain via Nix:

```sh
# Build
nix build

# Flash to ULX3S
nix run
```

Or manually with Yosys + nextpnr + Project Trellis:

```sh
yosys -p "synth_ecp5 -top top -json top.json" top.v
nextpnr-ecp5 --85k --json top.json --lpf ulx3s.lpf --textcfg top.config
ecppack top.config top.bit
fujprog top.bit
```

## Upstream

Built on examples from [ulx3s-misc](https://github.com/emard/ulx3s-misc),
particularly `dvi`, `dvi_in`, and `ecp5pll`.

## License

TODO
