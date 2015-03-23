# Pin Connections to Arduino

## Motor Driver to Arduino Connections

| Description | Arduino Pin Number |
| --- | --- |
| Channel A Direction | 7 |
| Channel A PWM | 9 |
| Channel A Current Sense | A3 |
| Channel B Direction | 8 |
| Channel B PWM | 10 |
| Channel B Current Sense | A2 |

## Encoder Counter to Arduino Connections

| Description | Arduino Pin Number |
| --- | --- |
| MOSI | 11 |
| MISO | 12 |
| SCK | 13 |
| Encoder Counter 1 Chip Select | 4 |
| Encoder Counter 2 Chip Select | 5 |
| Counter Enable | 6 |
| Interrupt Pin (With pull resistor) | 2 |

Pins 11-13 are SPI for the Arduino and are handled in the SPI Library <b>Do not use the pins.</b>

# Pin Connections to Peripherals
