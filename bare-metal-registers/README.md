# bare-metal-registers

Bypassing the Arduino IDE and Arduino's library abstractions entirely — 
writing and flashing raw AVR C using avr-gcc and avrdude directly from 
the terminal, to actually understand what digitalWrite() etc. hide.

## blink.c

Blinks the onboard LED (pin 13 / PORTB5) using direct register writes — 
DDRB to set the pin as output, PORTB to toggle it — instead of pinMode()/
digitalWrite(). Compiled with avr-gcc, meant to be flashed with avrdude.

## Status

- Toolchain (avr-gcc, avr-libc, avrdude) installed and working
- blink.c compiles cleanly
- Board detection: initially didn't show up in lsusb/dmesg at all despite 
  a lit power LED — turned out to be a loose USB connection, not a bad 
  cable. Confirmed real detection by watching `dmesg -w` live during a 
  fresh unplug/replug: showed up as idVendor=2341 (Arduino's official 
  vendor ID), assigned to /dev/ttyACM0.
- Currently blocked on flashing: user account needs to be in the `dialout` 
  group to access /dev/ttyACM0 without sudo. Ran `usermod -aG dialout`, 
  but /etc/group still shows no username under dialout — troubleshooting 
  in progress.

## Next
Fix the dialout group membership, then flash and confirm the physical 
LED blinks.
