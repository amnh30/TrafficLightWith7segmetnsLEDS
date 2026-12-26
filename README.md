# Traffic Light with 7-Segment Countdown

A traffic light cycle (red 10s, yellow 3s, green 10s) with the remaining seconds
shown on two 7-segment displays. The yellow phase flashes the displays and the
light itself, and the light switches off when the countdown reaches 00.

## Hardware

| Signal | Pin |
| --- | --- |
| Red / yellow / green LEDs | PB0 / PB1 / PB2 |
| Ones digit, 7-segment | PORTA (active low) |
| Tens digit, 7-segment | PORTC (active low) |

## Structure

- `main.c` — `RedActive()`, `YellowActive()` and `GreenActive()` each call
  `CountDown(tens, ones, light)`; that function drives the light, decrements the
  digits once per second and handles the flashing.
- `STD_Types.h` — fixed-width typedefs.
- `.cproject`, `.project`, `.settings/` — Eclipse AVR project files.
- `Test.mp4` — demo video.

## Build and run

Target is an AVR ATmega32 at 8 MHz.

```sh
avr-gcc -mmcu=atmega32 -DF_CPU=8000000UL -Os -o main.elf main.c
avr-objcopy -O ihex main.elf main.hex
avrdude -c usbasp -p m32 -U flash:w:main.hex
```

## License

MIT, see [LICENSE](LICENSE).
