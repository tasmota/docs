# SPS30 Particulate sensor

??? failure "This feature is not included in precompiled binaries"  

    When [compiling your build](Compile-your-build) add the following to `user_config_override.h`:

    For the **I²C** interface:
    ```arduino
    #define USE_SPS30         // [I2cDriver30] Enable Sensiron SPS30 particle sensor (I2C address 0x69) (+1.7 code)
    ```

    For the **UART** interface (serial protocol SHDLC):
    ```arduino
    #define USE_SPS30_SHDLC   // Enable SPS30 serial protocol (SHDLC), disables SPS30 I2C
    ```

    See [Selecting the interface](#selecting-the-interface) for how the two defines work together.

## Device information

The Sensirion SPS30 is a laser based, fan driven, MCERTS-certified particulate matter (PM) sensor with a I&#x00B2;C and UART interface ([datasheet](https://www.sensirion.com/fileadmin/user_upload/customers/sensirion/Dokumente/9.6_Particulate_Matter/Datasheets/Sensirion_PM_Sensors_Datasheet_SPS30.pdf)). The Tasmota driver implements both the I&#x00B2;C and the UART interface. The interface is selected when compiling.

### Mass Concentration Measurements

The device exposes the following data:

* Volumetric concentration (μg/m&#x00B3;):
  * PM1.0, PM2.5, PM4 and PM10
* Number concentration (binning, #/cm&#x00B3;):
  * PM0.5, PM1.0, PM2.5, PM4 and PM10
* Typical particle size (μm)

### Sampling

The module has a minimum sampling interval of 1 second in continuous mode (default).

### Automatic Cleaning

It implements an automatic fan cleaning routine, which sets the built-in fan speed to maximum for 10 seconds to clear out the detector chamber and accumulated dust on the fan blades. The default cleaning interval is 1 week of interrupted use, and resetting the sensor power also resets the built-in time counter for this. The current implementation does not support disabling this or setting a custom interval.

## Selecting the interface

The interface is chosen at compile time, so only the code of the selected interface is included in the firmware. This saves flash memory, which matters on ESP82xx.

The SPS30 driver is only active when `USE_SPS30_SHDLC` (UART) or both `USE_I2C` and `USE_SPS30` (I²C) are defined. `USE_SPS30_SHDLC` always takes precedence over I²C, so defining it is enough to compile the UART driver.

The optional defines `SPS30_ENABLE_SLEEP` and `SPS30_PARTS_PER_DECILITER` work with both interfaces.

!!! warning "Switching the interface requires a power cycle of the sensor"
    The SPS30 reads the state of the SEL pin only when it is powered up. After changing from I²C to UART (or back), and after changing the wiring of the SEL pin, disconnect the 5V supply of the sensor for a few seconds before restarting the ESP. A restart of the ESP alone does not switch the interface of the sensor.

## Configuration

The sensor has a 5 pin JST ZHR type connector, with a 1.5mm pitch ([connector](https://octopart.com/zhr-5-jst-279203), [datasheet](http://www.farnell.com/datasheets/1393424.pdf)).

Sensor and fan components require 5V VDD, so a 5V capable board (e.g. Wemos D1) or external power must be supplied.

Finding appropriate connectors/cables for this module are somewhat cumbersome, [SparkFun sells them](https://www.sparkfun.com/products/15103) with handy breadboard friendly breakout cables.

### I²C interface

According to the data sheet, the I²C interface can be used for cables shorter than 20 cm. For longer cable connections, the UART interface should be used. Pin 4 (SEL/Interface Select) must be connected to Pin 5/Ground to enable the I&#x00B2;C interface. This has to be done before or at the same time the sensor is powered up.

![SPS30 pinout I2C](_media/sps30-interface.png)

| Pin | SPS30 | ESP     |  Comment                  |
|-----|-------|---------|---------------------------|
| 1   | VDD   | +       | 5V ± 10%                  |
| 2   | SDA   | GPIOx   | 5V and 3.3V compatible    |
| 3   | SCL   | GPIOy   | 5V and 3.3V compatible    |
| 4   | SEL   | GND     | Pull to GND to enable I²C |
| 5   | GND   | GND     |                           |

#### Tasmota Settings

In the **_Configuration -> Configure Module_** page assign:

* GPIOx to `I2C SDA`
* GPIOy to `I2C SCL`

After saving the board will reboot and the particulate measurements will be displayed on the main page.

### UART interface

The UART interface is recommended for cables longer than 20 cm, as it is more robust against electromagnetic interference than I²C. Pin 4 (SEL/Interface Select) must be left floating (not connected) to enable the UART interface.

![SPS30 pinout UART](_media/sps30-uart.png)

The pins of the SPS30 are named from the point of view of the sensor. The receive pin of the sensor (RX, Pin 2) is connected to the transmit pin of the ESP and the transmit pin of the sensor (TX, Pin 3) to the receive pin of the ESP.

| Pin | SPS30 | ESP     |  Comment                         |
|-----|-------|---------|----------------------------------|
| 1   | VDD   | +       | 5V ± 10%                         |
| 2   | RX    | GPIOx   | ESP transmit, 5V and 3.3V compatible |
| 3   | TX    | GPIOy   | ESP receive, 5V and 3.3V compatible  |
| 4   | SEL   | -       | Leave floating to enable UART    |
| 5   | GND   | GND     | Connect to GND of the ESP        |

The serial interface uses 115200 baud, 8 data bits, no parity and 1 stop bit (8N1).

#### Tasmota Settings

In the **_Configuration -> Configure Module_** page assign:

* GPIOx to `SPS30 Tx`
* GPIOy to `SPS30 Rx`

The options `SPS30 Tx` and `SPS30 Rx` are only available in the GPIO list when `USE_SPS30_SHDLC` was defined when compiling. After saving the board will reboot and the particulate measurements will be displayed on the main page.

!!! tip "Hardware or software serial"
    Depending on the selected GPIOs, Tasmota uses a hardware UART or software serial. At 115200 baud, software serial on the ESP8266 can be unreliable, especially while WiFi is busy. If you see timeouts or checksum errors, use GPIOs of a hardware UART. If a hardware UART is used by the driver, the serial console of Tasmota is no longer available.
