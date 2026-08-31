# bare-metal-registers

Bypassing the Arduino IDE and Arduino's library abstractions entirely —
writing and flashing raw AVR C using avr-gcc and avrdude directly from
the terminal, to actually understand what digitalWrite() and friends
hide underneath.

## blink.c

Blinks the onboard LED (pin 13 / PORTB5) using direct register writes —
DDRB to set the pin as an output, PORTB to toggle it high/low —
instead of pinMode()/digitalWrite(). Compiled with avr-gcc, no
Arduino core library involved at all.

## Build + flash (manual, no IDE)

avr-gcc -mmcu=atmega328p -DF_CPU=16000000UL -Os -Wall -o blink.elf blink.c
avr-objcopy -O ihex -R .eeprom blink.elf blink.hex
avrdude -c arduino -p atmega328p -P /dev/ttyACM0 -b 115200 -U flash:w:blink.hex:i

Three separate, visible steps instead of one IDE "Upload" button:
1. avr-gcc compiles C source into an ELF binary targeting the ATmega328P
2. avr-objcopy converts that ELF into a plain Intel HEX file
3. avrdude writes the HEX file into flash memory over serial

## Status

- Toolchain (avr-gcc, avr-libc, avrdude) installed and working
- blink.c compiles cleanly
- Board detection initially failed silently despite a lit power LED —
  turned out to be a loose USB connection. Confirmed real detection by
  watching dmesg -w live during a fresh unplug/replug: showed up as
  idVendor=2341 (Arduino's official vendor ID) on /dev/ttyACM0
- Flashing was blocked by a Linux permissions issue: user account
  wasn't in the dialout group, which controls access to serial devices.
  Fixed with usermod -aG dialout, applied immediately with newgrp
  instead of a full logout
- Flashed successfully — LED on pin 13 confirmed blinking, driven
  entirely by direct DDRB/PORTB register writes, zero Arduino library
  code running on the chip

## Next

- External interrupt via direct register access (EICRA/EIMSK) instead
  of attachInterrupt(), using a button
- PWM without analogWrite(), via timer registers directly
