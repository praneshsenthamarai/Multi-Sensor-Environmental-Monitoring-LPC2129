# Smart Agriculture and Environmental Monitoring System using LPC2129

## Project Description

This embedded systems project uses the **LPC2129 microcontroller** to
monitor temperature, light intensity, soil moisture, and water presence.
It reads sensor values through the ADC, displays the readings on a 16x2
LCD, and sends monitoring information through UART0 serial
communication.

The system indicates operating conditions using three LEDs: - **Green:**
SAFE - **Yellow:** WARNING - **Red:** WATER ALERT

The current program reports a warning when the temperature is 40°C or
above, or when soil moisture is below 30%. A water sensor detection
triggers the water alert status.

## Features

-   Temperature monitoring through ADC channel 0.
-   Light-intensity monitoring through ADC channel 1.
-   Soil-moisture monitoring through ADC channel 2.
-   Water detection through a digital input.
-   Temperature, soil moisture, and light status displayed on a 16x2
    LCD.
-   Sensor readings and system status transmitted through UART0.
-   Green, yellow, and red LED status indication.
-   Continuous monitoring with an approximately one-second update
    interval.
-   Separate drivers for ADC, LCD, UART0, and Timer 0 delay.

## Hardware Requirements

-   LPC2129 microcontroller / compatible LPC21xx development board
-   Temperature sensor with analog output
-   LDR / light sensor circuit with analog output
-   Soil-moisture sensor with analog output
-   Water detection sensor
-   16x2 LCD
-   Green, yellow, and red LEDs
-   Suitable power supply and connecting wires
-   UART-to-USB interface or serial communication interface

## Software Requirements

-   Embedded C development environment and LPC21xx-compatible compiler
-   LPC21xx device header (`lpc21xx.h`)
-   Serial terminal software for UART monitoring
-   LPC2129 programming/debugging setup

## Pin and Peripheral Configuration

  Peripheral / Signal    Configuration in source
  ---------------------- -----------------------------------------
  Temperature sensor     ADC channel 0
  LDR / light sensor     ADC channel 1
  Soil-moisture sensor   ADC channel 2
  Water sensor           P0.5 (active-low detection in the code)
  Green LED              P0.0
  Yellow LED             P0.1
  Red LED                P0.2
  UART0                  TXD0 and RXD0 selected through PINSEL0
  LCD                    4-bit interface using Port 1

Confirm the actual wiring and pin mapping with your circuit before
powering the board.

## Project File Structure

``` text
Smart-Agriculture-Monitoring/
│
├── README.md
├── main.c
├── header.h
├── adc_driver.c
├── delay.c
├── lcd_driver.c
└── uart0_driver.c
```

## Working Principle

1.  The microcontroller initializes the ADC, UART0, LCD, and GPIO
    peripherals.
2.  ADC channel 0 is read and converted into a temperature value using
    the formula in `main.c`.
3.  ADC channel 1 is read to obtain the light-sensor value. A value
    greater than 600 is classified as NORMAL; otherwise, it is
    classified as LOW.
4.  ADC channel 2 is read to calculate the soil-moisture percentage. The
    result is limited to the range 0--100%.
5.  The digital water-sensor input is checked. A LOW input is treated as
    water detection.
6.  The LCD displays temperature, soil moisture, and light status.
7.  UART0 transmits the sensor readings and system status.
8.  The LEDs indicate the current status:
    -   **WATER ALERT:** water is detected; red LED is selected.
    -   **WARNING:** temperature is at least 40°C or soil moisture is
        below 30%; yellow LED is selected.
    -   **SAFE:** neither alert condition is present; green LED is
        selected.
9.  The monitoring cycle repeats after a delay of approximately one
    second.

## UART Communication

UART0 is initialized at **9600 baud**. The program transmits
temperature, light ADC value, light status, soil-moisture percentage,
water-sensor status, and the overall system status.

Example output (values are illustrative):

``` text
Temperature: 32 C
Light ADC: 720
Light: NORMAL
Soil Moisture: 45%
Water Sensor: NOT DETECTED
SYSTEM STATUS: SAFE
```

## Temperature and Sensor Notes

The temperature conversion currently used in `main.c` is:

``` c
temperature = ((adc_value * 3.3f) / 1023.0f) * 100.0f;
```

The soil-moisture percentage is calculated from the ADC reading using
the constants in the source code. These formulas and threshold values
should be calibrated for the actual sensors and circuit.

## How to Build and Run

1.  Clone or download this repository.
2.  Open the source files in an LPC21xx-compatible Embedded C
    development environment.
3.  Ensure the LPC21xx device header and target microcontroller settings
    are configured.
4.  Add all `.c` files to the project and ensure the header is named
    `header.h`.
5.  Build the project and resolve any toolchain or device-configuration
    errors.
6.  Connect and program the LPC2129 development board.
7.  Open a serial terminal at **9600 baud** to view UART0 output.
8.  Verify the sensor readings, LCD display, and LED indications using
    safe test conditions.

## Important Notes

-   Sensor output ranges, active levels, and wiring must match the
    assumptions in the program.
-   Calibrate the temperature and soil-moisture conversion formulas for
    the sensors used.
-   The delay function depends on the microcontroller clock
    configuration.
-   This is an educational monitoring project and should not be treated
    as a certified agricultural or safety-control system.

## Future Enhancements

-   Add sensor calibration and filtering for more stable readings.
-   Add data logging and historical monitoring.
-   Add wireless monitoring using an appropriate communication module.
-   Add configurable thresholds and additional sensor-fault detection.
-   Include a circuit diagram and hardware demonstration images.

## Author

**Your Name**
**Pranesh P**
Update this section with your name and project details.
