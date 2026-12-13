---
tags:
  - Bluetooth
  - BLE
  - EQ3
  - TRV
  - Eqiva
  - ESP32
---

# Eqiva eQ-3 thermostatic radiator valve :material-cpu-32-bit:

## Overview
<style>
  /* Hides the heading from the main content layout while keeping it fully functional for the right TOC */
  h2#overview {
    position: absolute;
    left: -9999px;
    top: 0;
    width: 1px;
    height: 1px;
    overflow: hidden;
  }
</style>

??? tip "This feature is included in tasmota32-bluetooth.bin"

    When [compiling your build](Compile-your-build), choose the `tasmota32-bluetooth` build variant or add the following to `user_config_override.h`:
    ```c++
	#define USE_BLE_ESP32
	#define USE_EQ3_ESP32
    ```

This driver enables the control of Eqiva thermostatic radiator valves (TRVs).

[![Eqiva eQ-3 Bluetooth Smart TRV](_media/eq3-trv/eqiva-bluetooth-smart-trv.png)](_media/eq3-trv/eqiva-bluetooth-smart-trv.png){: style="float: right; width: 150px; transition: transform 0.2s;" onmouseover="this.style.transform='scale(2.5) translateX(-30px)'" onmouseout="this.style.transform='scale(1)'" }

These models are compatible:

* Eqiva eQ-3 Bluetooth Smart (141771E0/141771E0A)
* Eqiva eQ-3 Bluetooth Smart UK version (142461D0)

Other Eqiva eQ-3 models should work as well. Ensure you select a Bluetooth model, as non-Bluetooth versions are available.

<div style="clear: both;"></div>

For advanced device settings, hardware configuration, or troubleshooting, the official user manuals can be highly helpful: [DE/EN](_media/eq3-trv/CC-RT-BLE-EQ_UM_DE-EN.pdf) | [FR/NL](_media/eq3-trv/CC-RT-BLE-EQ_UM_FR-NL.pdf) | [PL/IT](_media/eq3-trv/CC-RT-BLE-EQ_UM_PL-IT.pdf).

## Custom firmware

There is a custom firmware available for the eQ-3 thermostat. Please visit the [GitHub firmware repo of David Buezas](https://github.com/dbuezas/eq3-custom-fw). Here you will find all news and information about installing and configuring the powerful firmware. Items marked with ② are only available with the custom firmware.

Using this custom firmware provides significant advantages and introduces new features to Tasmota:

- Passive Telemetry: The firmware periodically broadcasts its state via BTHome v2 beacons. Tasmota can read these advertisements directly from the air to update device states instantly. When the beacons are encrypted and the decryption failed, it is indicated by the <del>🔑</del> symbol. In that case, use the [`MI32Keys`](Commands.md#mi32keys) command to tell Tasmota the decryption key, that you have configured in the custom firmware web app.
- Enhanced Data Fields: Through these broadcasts, Tasmota can now capture and display the ambient room temperature and the precise battery level as a percentage, alongside valve position and operation modes.
- Better Battery Life: Since Tasmota processes the passive broadcasts, the need for continuous, energy-draining connection-based polling cycles is drastically reduced.
- Pairing Options: The custom firmware offers pair-less connection options and a settable pairing PIN. Removing the requirement for a PIN makes the initial connection of the TRV to Tasmota very easy. For enhanced security, the pairing PIN can be enabled and paired later on.

## Operation modes

The eQ-3 TRV has 3 modes of operation:

| Mode | Description |
| :--- | :--- |
| 🕗 auto | Follows the week program. A temperature different from the week program can be set at any time, but at the next programmed timeslot the valve will switch back to the preset temperature. |
| ✋ manual | Keeps the current requested temperature. |
| 🌴 holiday | Keeps the temperature set for the holiday duration and then automatically switches back to *auto* mode and running the week program. |

These 3 modes can be set and configured using different commands
described below.

## Setup
Before you can use the TRV, you will need to enable Bluetooth on the valve:

1. Press the Mode/Menu button for at least 3 seconds.
2. Select the menu item `bLE` with the control wheel and confirm by pressing the
control wheel shortly.
3. The display will show `OFF` to deactivate the function or `On` to activate the
function.
4. Confirm by pressing the control wheel shortly.
 
!!! note "Pairing Process"
    Depending on the firmware version of your TRV, physical pairing may be required:
    
    * **No pairing needed:** On older versions, it is sufficient to just turn Bluetooth on (`bLE` to `On`).
    * **Manual pairing required:** If the device does not connect automatically, you must pair it manually via the Tasmota console.
	* **Custom Firmware:** The pairing behavior of the [custom firmware](#custom-firmware) depends on its settings. Initially, it is a good idea to configure the TRV to not ask for a PIN.
    
      **Important:** Place the ESP32 and the TRV within a few centimeters of each other during setup. Pairing will fail if the distance is too large due to low signal strength during the initial key exchange.
      
      1. Press and hold the control wheel on the TRV until `PAIr` is briefly displayed. It is best to stop background polling during pairing (e.g., `TRVPeriod 0` and `MI32Period 0`).
      2. The TRV will then temporarily display a 6-digit PIN code in two sequential parts (e.g., `123-` followed by `-456`).
      3. Combine these parts into a single 6-digit PIN (e.g., `123456`).
      4. Open the Tasmota Web Console and execute the [`BLEPair`](Commands.md#blepair) command using the TRV's MAC address and the PIN:  
         `BLEPair <MAC or BLEAlias> <PIN>`
    
    *Tip:* If you see a `FAILNOSERVICE` message in the Tasmota log, this is a primary indicator that pairing is required. Monitor the log and repeat the `BLEPair` command a few times if necessary, until the log explicitly confirms that it has successfully paired.
    
    *Note: Make sure the Eqiva smartphone app is closed, as the TRV only connects to one device at a time.*

Next you will need to make sure that BLE is enabled in Tasmota:

1. Configuration
2. Configure BLE
3. Enable Bluetooth

If the TRV is not already displayed on the Tasmota main menu, you can follow these steps to determine the MAC address of the TRV:

1. Go to the BLE menu in Tasmota
2. Enable active scan
3. Type in the Tasmota console: [`TRVDevList`](#trvdevlist)

This will give you the MAC address of each valve.
        
!!! tip
                                                                  
    * Enable only one valve at a time as this makes it easier to identify
    * You might need to wait a minute or so or repeat the [`TRVDevList`](#trvdevlist) command a few times before the devices have been properly identified
    * Keep in mind that the original TRV does NOT report the current temperature, only the requested target temperature. However, if the TRV runs the [custom firmware](#custom-firmware), the ambient room temperature will be displayed. Alternatively, the Xiaomi Thermometer LYWSD03MMC makes a perfect combo for measuring the room temperature


After configuring, Tasmota will poll the discovered valves and publish their state under `stat/EQ3/<MAC Address>`. If you have configured an alias for the MAC address of the valve, the topic changes to `stat/EQ3/<BLEAlias>`. To configure an alias use the command [`BLEAlias`](Commands.md#blealias).

The interval between polls can be configured by using the command [`TRVPeriod`](#trvperiod). Tasmota needs to have an NTP or RTC time configured for this to work.

## Operating your TRV

There are two ways to control your TRV:

* The Tasmota Console (convenient for setup)  
    Syntax: `TRV <MAC> <subcommand> [options]`  
    Example: `TRV 001A2216A458 settemp 21.5`
* MQTT  
    Syntax: `cmnd/<tasmota_topic>/EQ3/<MAC>/<subcommand> [options]`  
    Example: `cmnd/ble_esp32/EQ3/001A2216A458/settemp 22.5`

As shown in the example above, the MQTT command topic and payload are composed of the following elements:

* Standard Tasmota `%prefix%` (e.g., `cmnd` for sending commands)
* `%topic%` of the Tasmota BLE gateway (e.g., `ble_esp32` in this example)
* An `EQ3` element to specify that the command is for the EQ3 driver
* The MAC address or alias of the TRV
* The subcommand sent to the TRV
* Optional parameters or values required by the subcommand (passed as the MQTT payload)

The available subcommands are described in the [TRV subcommands](#trv-subcommands) section.

## Available commands

### Base commands
| Command | Description and parameters |
| :--- | :--- |
| TRVPeriod<a class="cmnd" id="trvperiod"></a> | `<seconds>` = EQ3 poll interval in seconds.<br>During this interval, a `poll` ([`state`](#state)) command is automatically sent to every TRV.<br>`0` = disables automatic polling.<br>`1` = immediately starts a poll cycle, but does not change its value.<br>At boot time, this value is set to [`TelePeriod`](Commands.md#teleperiod). |
| TRVRetries<a class="cmnd" id="trvretries"></a> | `<retries>` = maximum number of command transmission retries to the TRV (`0..10`).<br>At boot time, this value is set to `4` |
| TRVMinRSSI<a class="cmnd" id="trvminrssi"></a> | `<rssi>` = minimum RSSI signal strength threshold for discovering TRV devices (`-99..0`).<br>At boot time, this value is set to `-99` |
| TRVOnlyAliased<a class="cmnd" id="trvonlyaliased"></a> | `<value>` = EQ3 OnlyAliased parameter.<br>`0` = all devices will be processed (default).<br>`1` = only devices with an alias will be processed.<br>`2` = only devices whose alias starts with `EQ3` will be processed. |
| TRVAliasAsTopic<a class="cmnd" id="trvaliasastopic"></a> | `<value>` = EQ3 AliasAsTopic parameter.<br>`0` = MAC address is used as MQTT topic.<br>`1` = Alias is used as MQTT topic (default). |
| TRVHideFailedPoll<a class="cmnd" id="trvhidefailedpoll"></a> | `<value>` = hide failed periodic polling responses.<br>`0` = send MQTT response even if polling fails.<br>`1` = hide/suppress MQTT response when a periodic polling fails (default). |
| TRVDevList<br>TRVScan<a class="cmnd" id="trvdevlist"></a> | Display all discovered TRVs. |
| TRVReset<a class="cmnd" id="trvreset"></a> | Remove all known devices and clear the command queue. |

### TRV subcommands

Commands must follow the syntax `TRV <MAC> <subcommand> [options]` as explained in the [Operating your TRV](#operating-your-trv) section.

| Subcommand | Description and parameters |
| :--- | :--- |
| <a class="cmnd" id="state"></a>state | Request the current valve state without changing any settings, except for synchronizing the time on the valve.<br>Note: If your ESP32 Tasmota is not synchronized with a valid date and time, this command will set the wrong time and date on the TRV. See [settime](#settime). |
| <a class="cmnd" id="info"></a>info | Request the firmware version without changing any settings. |
| <a class="cmnd" id="settemp"></a>settemp | `<temperature>` = set the desired target temperature |
| <a class="cmnd" id="valve"></a>valve | `<value>` = control the valve state<br>`off` = enable frost protection<br>`on` = open the valve completely<br>Note: If set to *auto* or *holiday*, the valve switches back to the target temperature at the next timeslot. To set the valve permanently, please use the commands [`on`](#on) or [`off`](#off). |
| <a class="cmnd" id="on"></a>on | Set mode to *manual* and open the valve completely.<br>This can potentially extend battery life during the summer when the central heating is inactive.<br>Note: Temperature will be set to and reported as 30 °C. |
| <a class="cmnd" id="off"></a>off | Set mode to *manual* and enable frost protection.<br>Note: Temperature will be set to and reported as 4.5 °C. |
| <a class="cmnd" id="mode"></a>mode | `<value>` = define the current operating mode<br>`auto` = same as [`auto`](#auto), see below<br>`manual` = same as [`manual`](#manual), see below<br>`on` = same as [`on`](#on), see above<br>`off` = same as [`off`](#off), see above<br>`heat` = same as [`on`](#on), see above<br>`cool` = same as [`off`](#off), see above<br>Note: The third mode *holiday* can only be set with the [`setholiday`](#setholiday) command. |
| <a class="cmnd" id="auto"></a>auto | Set operating mode to *auto*.<br>Run the week program as stored in the TRV.<br>Note: Setting a custom temperature or switching to day/night mode will be overridden at the next programmed timeslot. |
| <a class="cmnd" id="manual"></a>manual | Define *manual* as the current operating mode.<br>Disable the week program and keep the temperature as selected with *settemp / day / night*. |
| <a class="cmnd" id="day"></a>day | Switch to the configured comfort temperature. |
| <a class="cmnd" id="night"></a>night | Switch to the configured reduction temperature. |
| <a class="cmnd" id="setdaynight"></a>setdaynight | `<daytemp> <nighttemp>` = set the comfort and reduction temperature |
| <a class="cmnd" id="boost"></a>boost 🔥 | `[<value>]` = activate boost mode (valve opens 80% for 5 minutes). This is the default when no parameter is given.<br>`0` / `off` = deactivate boost mode (same as [`unboost`](#unboost))<br>Note: Boost mode stops automatically after 5 minutes. |
| <a class="cmnd" id="unboost"></a>unboost | Deactivate boost mode. |
| <a class="cmnd" id="lock"></a>lock 🔒 | `[<value>]` = disable TRV buttons (child lock). This is the default when no parameter is given.<br>`0` / `off` = enable TRV buttons (same as [`unlock`](#unlock)) |
| <a class="cmnd" id="unlock"></a>unlock | Enable TRV buttons. |
| <a class="cmnd" id="window"></a>window 🪟 | `<value>` = set window state of the TRV<br>`0` = set window state to `closed`<br>`1` = set window state to `open`<br>Attention: When you set the window state to `open` on a TRV with stock firmware, the TRV will never leave that state until you set it to `closed` via `window 0`. When your TRV is running the [custom firmware](#custom-firmware), the normal window open countdown is started. |
| <a class="cmnd" id="settime"></a>settime | `[<time>]` = synchronize the current Tasmota time to the TRV if no parameter is given.<br>To send a custom time, provide it in the `yyMMddhhmmss` format (byte-by-byte decimal to hexadecimal conversion ) or use the [Hex Generator](#hex-generator).<br>Note: If your ESP32 Tasmota is not synchronized with a valid date and time, running this command without parameters will set an incorrect time and date on the TRV. |
| <a class="cmnd" id="setprofile"></a>setprofile | `<day> <temperature>-<timeslot>,<temperature>-<timeslot>,...` = set the temperature schedule for the given day<br>`0` = Saturday, `1` = Sunday, ... `6` = Friday<br>It is also possible to group days: `7` = weekend, `8` = workday, `9` = everyday.<br>Up to seven pairs can be provided. Each temperature is maintained **until** the associated time.<br>Syntax: `<day> <temperature>-<timeslot>,<temperature>-<timeslot>` (e.g., `8 21.0-07:30,18.0-22:00,16.0-24:00`)<br>Note: The last timeslot must always end at `24:00`, otherwise a default temperature is applied to the remaining time. |
| <a class="cmnd" id="reqprofile"></a>reqprofile | `<day>` = read the temperature schedule for the given day<br>`0` = Saturday, `1` = Sunday, ... `6` = Friday |
| <a class="cmnd" id="setholiday"></a>setholiday | `<end-date>,<end-time> <temperature>` = set the operating mode to *holiday*<br>The format for date and time must be `YY-MM-DD,hh:mm` (e.g., `26-12-24,18:00`).<br>The holiday mode will automatically terminate and resume *auto* mode once the end date and time are reached.<br>Note: Time is set in 30-minute steps. During the holiday period, the TRV ignores week programs. To end holiday mode manually, call [`auto`](#auto) or [`manual`](#manual). |
| <a class="cmnd" id="setwindowtempdur"></a>setwindowtempdur | `<temperature> <duration>` = set the window open detection temperature and duration in minutes<br>Syntax: `<temperature> <duration>` (e.g., `12.0 15`) |
| <a class="cmnd" id="offset"></a>offset | `<temperature>` = set the temperature offset for calibration (e.g., `-1.5` or `2.0`) |

### Results

After submitting a command, you will see one or more of the following results:

| Status | Description |
| :--- | :--- |
| queued | Command has been accepted by the BLE driver. |
| DONENOTIFIED | Command has been successfully processed by the TRV, and the results are sent in JSON format. |
| ignoredbusy | Only a single command can be accepted in the queue at a time. During the processing of a TRV command, subsequent commands will be rejected. Please resubmit. |
| FAILCONNECT | Connection to the TRV failed after the configured number of automatic retries (see [`TRVRetries`](#trvretries)). Please resubmit. |

## Reported values

The TRV reports all available values in a JSON-formatted response. The included fields depend on the context, so not all fields are sent every time.  
Here is an example of what the response for the [`settemp`](#settemp) command can look like:

```json
{
  "cmd": "settemp",
  "result": "ok",
  "MAC": "001A2216A458",
  "tas": "ble-esp32-0936",
  "RSSI": -79,
  "Firmware": "1.48",
  "stattime": 1786795200,
  "temp": 21.0,
  "posn": 95,
  "mode": "auto",
  "hassmode": "auto",
  "boost": "inactive",
  "window": "closed",
  "state": "unlocked",
  "battery": "GOOD",
  "dst": "set",
  "windowtemp": 12.0,
  "windowdur": 15,
  "day": 21.0,
  "night": 17.0,
  "offset": 0.0
}
```

### JSON Response Fields

| Payload Example {:style="white-space:nowrap;"} | Description |
| :--- | :--- |
| `#!json "cmd":"state"` | Recent command the response is given for. |
| `#!json "result":"ok"` | Execution result of the command: `ok` or `fail`. |
| `#!json "MAC":"001A2216A458"` | MAC address of the TRV. It always returns the actual MAC address, even if an alias was used in the command. |
| `#!json "Alias":"Office"` | Alias of the TRV. This is included when an alias is set for the device. |
| `#!json "tas":"ble-esp32-0936"` {:style="white-space:nowrap;"} | Hostname of your Tasmota device. |
| `#!json "RSSI":-79` | BLE signal strength in dBm. |
| `#!json "Firmware":"1.48"` | Firmware version of the TRV. |
| `#!json "stattime":1786795200` | Timestamp in seconds since Unix Epoch (January 1st, 1970). |
| `#!json "temp":21.0` | Target temperature. |
| `#!json "posn":95` | Valve position (`0` = closed, `100` = fully opened). |
| `#!json "mode":"auto"` | Operating mode (`manual`, `auto` or `holiday`). |
| `#!json "hassmode":"auto"` | Mode mapped for Home Assistant usage: `auto` (= mode *auto*), `off` (frost protection enabled), `heat` (valve is open/heating), or `idle` (valve is closed/target temperature reached). |
| `#!json "boost":"inactive"` | Boost mode status (`active` or `inactive`). Valve opens 80% for 5 minutes. |
| `#!json "dst":"set"` | Specifies whether daylight saving time is automatically adjusted (`set` or `unset`). |
| `#!json "window":"closed"` | Status of the window open detection (triggered by a sudden temperature drop or via the [`window`](#window) command): `open` or `closed`. |
| `#!json "state":"unlocked"` | Child lock status (disables the physical buttons on the TRV): `locked` or `unlocked`. |
| `#!json "battery":"GOOD"` | Battery status of the TRV (`GOOD` or `LOW`). |
| `#!json "BattLevel":91` | Battery level of the TRV in percent. [^②^](#custom-firmware) |
| `#!json "BattVolt":2.731` | Battery voltage of the TRV in Volt. [^②^](#custom-firmware) |
| `#!json "Ambient": 20.6` | Ambient room temperature reported by the TRV. [^②^](#custom-firmware) |
| `#!json "holidayend":"28-01-02 10:00"` {:style="white-space:nowrap;"} | End date and time of the holiday mode, if the mode is active. |
| `#!json "windowtemp":12.0` | Configured temperature for the window open detection. |
| `#!json "windowdur":15` | Configured duration (in minutes) for the window open detection. |
| `#!json "day":21.0` | Configured comfort temperature. |
| `#!json "night":17.0` | Configured reduction temperature. |
| `#!json "offset":0.0` | Configured temperature offset for calibration. |
| `#!json "profiledayset":4` | The day or group of days the profile was set for (`0` ... `9`). Result of the [`setprofile`](#setprofile) command. |
| `#!json "profileday<n>":"17.0-07:00,`<br>`23.0-10:00,17.0-17:00,`<br>`21.0-23:00,17.0-24:00"` | The temperature profile for the requested day, where `<n>` ranges from `0` to `6`. Result of the [`reqprofile`](#reqprofile) command. |
| `#!json "Btn1":0` | Wheel button state (when TRV is locked): [^②^](#custom-firmware)<br>`0` = released, `1` = short press, `4` = long press, `128` = held |
| `#!json "Btn2":1` | Left button state (when TRV is locked): [^②^](#custom-firmware)<br>`0` = released, `1` = short press, `4` = long press, `128` = held |
| `#!json "Btn3":4` | Right button state (when TRV is locked): [^②^](#custom-firmware)<br>`0` = released, `1` = short press, `4` = long press, `128` = held |
| `#!json "Wheel":-1` | Rotary wheel movement (when TRV is locked): [^②^](#custom-firmware)<br>`0` = idle, `>0` = steps clockwise, `<0` = steps counter-clockwise |

## Control Examples

Request the current status without changing any settings:
```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/state
```

Set the target temperature to 21.5 °C:
```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/settemp 21.5
```

Select the *auto* operating mode to run the weekly schedule stored in the TRV:
```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/auto
```

Select the *manual* operating mode to disable the weekly schedule and maintain the currently selected temperature:
```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/manual
```

Select the *holiday* operating mode to suspend the weekly schedule or manual temperatures until January 2nd, 2028 at 10:00, and set the temperature to 18.5 °C:
```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/setholiday 28-01-02,10:00 18.5
```

Switch the target temperature to the configured comfort level:
```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/day
```

Switch the target temperature to the configured reduction level:
```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/night
```

!!! info
    Setting a custom temperature or switching to day/night mode will be overridden at the next programmed timeslot.

Disable the TRV and enable frost protection until the next programmed timeslot:
```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/valve off
```

Permanently disable the TRV and enable frost protection:
```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/off
```

Disable the TRV and open the valve completely (potentially extending battery life during summer when the central heating is inactive) until the next programmed timeslot:
```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/valve on
```

Permanently disable the TRV and open the valve completely:
```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/on
```

Change the configured comfort and reduction temperatures to 22.0 °C and 17.5 °C:
```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/setdaynight 22 17.5
```

Activate boost mode (valve opens 80% for 5 minutes):
```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/boost
```

Disable the TRV buttons (enable child lock):
```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/lock
```

Synchronize the current Tasmota time to the TRV:
```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/settime
```

Set a custom time and date manually (byte-by-byte decimal to hexadecimal conversion):

* Date and time: August 15th, 2026 at 14:30:00
* Decimal representation: `26 - 08 - 15 - 14:30:00`
* Hexadecimal conversion: `1A - 08 - 0F - 0E:1E:00` (`YYMMDDHHMMSS` in hex)
* Concatenated payload: `1A080F0E1E00`

```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/settime 1A080F0E1E00
```

Alternatively, use this interactive generator to create the command payload for any custom date and time:

<div id="hex-generator" style="background-color: var(--md-code-bg-color, #f8f9fa); border: 1px solid var(--md-typeset-color, #e0e0e0); border-radius: 4px; padding: 15px; margin: 20px 0;">
  <p style="margin-top: 0; font-weight: bold;">Tasmota settime Hex Generator</p>
  <div style="display: flex; gap: 10px; margin-bottom: 10px; flex-wrap: wrap;">
	<input type="date" id="trv-date" style="padding: 5px; border-radius: 4px; border: 1px solid #ccc;">
	<input type="time" id="trv-time" step="1" style="padding: 5px; border-radius: 4px; border: 1px solid #ccc;">
	<button onclick="generateTrvHex()" style="padding: 5px 15px; border-radius: 4px; background-color: #2ed573; color: white; border: none; cursor: pointer; font-weight: bold;">Generate</button>
  </div>
  <div style="display: flex; align-items: center; gap: 10px; flex-wrap: wrap;">
	<span>Resulting Command:</span>
	<code id="trv-result" style="background-color: var(--md-default-bg-color); color: var(--md-typeset-color); padding: 5px 8px; border-radius: 4px; font-weight: bold; font-size: 13px; border: 1px solid #dcdcdc;">TRV &lt;MAC&gt; settime ...</code>
  </div>
</div>

<script>
function generateTrvHex() {
  const dateVal = document.getElementById('trv-date').value;
  const timeVal = document.getElementById('trv-time').value;
  if (!dateVal || !timeVal) {
	document.getElementById('trv-result').innerText = "Please select date and time first!";
	return;
  }
  const d = new Date(dateVal + 'T' + timeVal);
  const yy = String(d.getFullYear()).slice(-2);
  const MM = String(d.getMonth() + 1).padStart(2, '0');
  const dd = String(d.getDate()).padStart(2, '0');
  const hh = String(d.getHours()).padStart(2, '0');
  const mm = String(d.getMinutes()).padStart(2, '0');
  const ss = String(d.getSeconds()).padStart(2, '0');
  
  // Helper function to convert numeric string values to a 2-digit uppercase hex string
  const toHex = val => parseInt(val, 10).toString(16).toUpperCase().padStart(2, '0');
  const hexStr = toHex(yy) + toHex(MM) + toHex(dd) + toHex(hh) + toHex(mm) + toHex(ss);
  
  document.getElementById('trv-result').innerText = "TRV <MAC> settime " + hexStr;
}

// Create a date and time object based on the user's local timezone
const localNow = new Date();
const localYear = localNow.getFullYear();
const localMonth = String(localNow.getMonth() + 1).padStart(2, '0');
const localDay = String(localNow.getDate()).padStart(2, '0');
const localHours = String(localNow.getHours()).padStart(2, '0');
const localMinutes = String(localNow.getMinutes()).padStart(2, '0');
const localSeconds = String(localNow.getSeconds()).padStart(2, '0');

// Pre-fill input fields with the local date and time values on page load
document.getElementById('trv-date').value = localYear + '-' + localMonth + '-' + localDay;
document.getElementById('trv-time').value = localHours + ':' + localMinutes + ':' + localSeconds;
</script>

Set the temperature schedule for Tuesday (day 3):

* 20.5 °C until 07:30
* 17.0 °C until 17:00
* 22.5 °C until 22:00
* 18.0 °C until 24:00

```mqtt
cmnd/ble_esp32/EQ3/001A2216A458/setprofile 3 20.5-07:30,17.0-17:00,22.5-22:00,18.0-24:00
```

