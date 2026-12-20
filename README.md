# uSDX Plus Firmware 1.03c

M0GLU's uSDX Plus firmware for a 20 MHz ATmega328P and a 128×64 SH1106 OLED. This release brings together the recent display, band memory, CW and DSP updates.

![M0GLU's blue uSDX Plus transceiver showing the large frequency readout in USB receive mode](usdx-plus-m0glu.jpg)

*M0GLU's uSDX Plus tuned to 14.204340 MHz.*

## Display and controls

- **Large frequency readout.** The lower half of the screen shows 32-pixel frequency digits. An underline marks the tuning step. VFO A/B, mode and the receive/transmit indicator sit above the frequency.
- **S-meter and voltage.** The S-meter is on the upper left, with the calibrated supply voltage on the upper right and a separate row for decoded CW text. The OLED S-meter menu offers Off, dBm, S, S-bar and WPM. The separate voltage field replaces the old Vss menu option.
- **Menu layout.** Menus show larger values and clear the radio status when opened. The home screen is redrawn when the menu closes. The fixed callsign banner has been removed.
- **Brightness.** OLED menu item `10.1 Brightness` adjusts contrast from 0 to 255 and saves the setting in EEPROM. The display dims after 30 seconds of inactivity and returns to the selected brightness when a control is used or transmission starts. The LCD build retains its backlight toggle.
- **Display updates.** Frequency and S-meter refreshes are timed. The firmware redraws changed characters and digits to limit unnecessary transfers to the OLED.
- **CW receive indicator.** In CW mode with the CW decoder enabled, **R** lights during received dots and dashes and goes dark in the gaps. In other receive modes or with the decoder disabled, **R** stays on during reception.

## Voltage, band memory and oscillator settings

- **Voltage sampling.** The 1 MΩ / 10 kΩ divider uses an eight-sample average and a single-point calibration. In M0GLU's radio, a measured 8.17 V had previously displayed as 7.70 V. The readout shows two decimal places. Once the first reading is available, sampling runs at 30-second intervals in receive mode to reduce recurring audio clicks. A menu, transmission or held button can postpone a reading.
- **Band profiles.** Each band remembers its last frequency, mode and filter. The radio starts on the last saved VFO and frequency, and it keeps the A and B VFO frequencies separately. Earlier frequency-only band records are imported. Settings are saved after roughly one second in receive mode, and EEPROM writes are limited to changed bytes. After adjusting a setting, allow 1–2 seconds in receive mode before turning off the radio.
- **Si5351 reference.** This build applies the configured `F_XTAL` value of 25,002,630 Hz after loading EEPROM settings. Set `F_XTAL` to match your oscillator calibration before compiling for another radio. The reference frequency menu accepts values up to 28 MHz to accommodate 27 MHz hardware.

## Firmware fixes and optimization

- Replaced sample shifting in the SSB transmit routine with a mirrored circular buffer. In the isolated AVR benchmark, the default routine used about 11.65% fewer cycles and produced identical outputs for the samples tested.
- Fixed CW message editing bounds and termination of messages loaded from EEPROM. Extended CW messages now use their individual storage sizes. Corrected the CQ repeat interval calculation, bounded the keyer speed used in timing calculations, and restored the saved Iambic mode at startup.
- Fixed AM drive scaling at low settings and removed duplicate assignments in the noise reduction smoothing code.
- Fixed buffer bounds and recovery after oversized commands in the optional CAT interface. Added frequency and mode validation and corrected the build condition for CAT audio streaming.

## Build and upgrade

1. Download and extract the [firmware ZIP](uSDX_Plus_M0GLU_1_03c.zip). Open `usdx_plus/usdx_plus.ino` in Arduino IDE and keep the four header files alongside it.
2. Select **Arduino Uno** as the build target. The core uses its standard 16 MHz time base, and `F_MCU` describes the radio's actual 20 MHz clock.
3. Review the hardware settings at the top of the sketch, then build and upload with your usual programmer or bootloader.

The EEPROM settings identifier is `1.02x`. Upgrades from 1.03a and 1.03b require no factory reset.

## Verification

| Configuration | Flash | Static SRAM |
| --- | ---: | ---: |
| SH1106 default | 31,838 bytes | 1,343 bytes |
| I²C LCD | 28,062 bytes | 1,238 bytes |
| SH1106 with extended CW messages | 32,234 bytes | 1,583 bytes |

The AVR simulation passed 690 checks, covering the display and CW indicator, EEPROM profiles and migration, and timing of display updates and voltage sampling.

## Credits and license

Firmware modifications and radio photo by **M0GLU**. The firmware is based on Guido PE1NNZ's QCX-SSB project and includes earlier work by VU3GWN. The original copyright and license notices are in the sketch included in the firmware ZIP.
