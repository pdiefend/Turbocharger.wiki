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

Headers for easier connection to communication buses and other microcontroller functions have been provided for your convince. These headers include Two Wire Interface (TWI; also known as I2C), Serial Peripheral Interface (SPI), Universal Asynchronous Receiver/Transmitter (UART), and finally two analog input enabled pins that are available in servo-standard pin-outs.

## SPI

The SPI communication bus can support one additional peripheral (or more if you are experienced). The SPI bus is shared with the LS7366R-S Quadrature Encoder Counters. Digital Pin 3 has been made available for use as a chip select pin for this peripheral and is available on this header. Please note that pin 3 is arranged next to Vdd and Ground such that pin 3 can also be used apart from SPI with a servo-standard pin-out. This was done such that pin 3, which is an interrupt-enabled pin on the Arduino Uno, can be used for am interrupt-enabled limit switch.

## UART

The UART communication bus is broken out above the SPI bus on the board. This is the hardware UART for the Arduino with no flow control or reset. This can be used if a peripheral needs Serial communications and the UART is not being used to talk to the computer. When programming through the USB port peripherals connected to this header must be disconnected.

## I2C/TWI

<b> PLEASE NOTE: SDA and SCL on the TWI header are labelled incorrectly and should be swapped on the first generation boards. </b>

The TWI has been made available for users who need the I2C communication protocol. On R3 Arduino Unos these pins are available on the digital side, but on R2 Arduino Unos these pins are only available with the analog input pins. In the interests of keeping this board inclusive, the TWI header is connected to Analog Pins A4 and A5. With this, if additional analog pins past A0 and A1 are needed and no I2C is needed, these pins can be directly used as analog inputs. Also, since all analog input pins are digital enabled as well, these pins can serve digital functions too.

## A0 and A1

A0 and A1 have been made available in servo-standard pin-outs. These pins were placed for easy addition of potentiometer feedback in case encoders are not needed or for easier use input. Additionally, these pins can be used for hobby servos, buttons, limit switches, or other low-pin count needs.

# Jumper Configuration

At assembly the board is configured such that both current sense channels are connected to their respective pins and the Vin Enable Jumper is opened. If you application requires more pins than were made available in the auxiliary headers (UART, SPI, TWI, A1, A0), you can cut the trace on the bottom of the board between the solder jumper pads to disable one or both current sense channels for an additional two analog input enabled pins. If your motor power supply is between 7-12V, the Vin Enable jumper can be closed by bridging the solder pads and powering the Arduino from the motor power supply. <b>Ensure this jumper is cleared before applying >12V to the motor Vin</b> otherwise the Arduino’s power regulator will fail.
