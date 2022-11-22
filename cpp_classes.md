<style>
    table {
        width: 100%;
    }

    table tr td a {
        display: block !important;
        height: 100% !important;
        width: 100% !important;
        padding: 7px !important;
        padding-left: 14px !important;
        padding-right: 14px !important;
        margin: -7px !important;
        margin-left: -14px !important;
        margin-right: -14px !important;
        color: inherit !important;
    }
    
    @media (prefers-color-scheme: dark) {
        .type {
            color: FireBrick;
            font-style: italic;
        }
    }

    @media (prefers-color-scheme: light) {
        .type {
            color: FireBrick;
            font-style: italic;
        }
    }
</style>

# C++ API

The C++ API, available via the header ft.hpp, implements classes for all devices defined by the C interface.

| Classes                         |
| ------------------------------- |
| [Device](#device)               |
| [InputDevice](#inputdevice)     |
| [Switch](#switch)               |
| [Digital](#digital)             |
| [Resistor](#resistor)           |
| [Voltmeter](#voltmeter)         |
| [Ultrasonic](#ultrasonic)       |
| [NCTTermistor](#ncttermistor)   |
| [ColorSensor](#colorsensor)     |
| [TrailFollower](#trailfollower) |
| [Counter](#counter)             |
| [Lamp](#lamp)                   |
| [Servo](#servo)                 |
| [MotorDevice](#motordevice)     |
| [Motor](#motor)                 |
| [Encoder](#encoder)             |
| [TXT](#txt)                     |

## Device

Base class for all devices.

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#device-getConn"><span class="type">int</span> getConn()</a></td>
        <td><a href="#device-getConn">Return device connector.</a></td>
    </tr>
</table>

### Methods

<h4 id="device-getConn"><span class="type">int</span> getConn()</h4>

Returns the device's connection number. See [ftobjects_connection](C_fttypes.md#ftobjects_connection)
for details.

## InputDevice

<h3> Extends Device </h4>

Base class for various sensors.

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#inputDevice-getState"><span class="type">int</span> getState()</a></td>
        <td><a href="#inputDevice-getState">Return value or state.</a></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-extendRange"><span class="type">void</span> extendRange(<span class="type">unsigned int</span> mode)</a></td>
        <td><a href="#inputDevice-extendRange">Set input range mode.</a></td>
    </tr>
    <tr>
        <td colspan="2" style="text-align:center;"><b>Inherited Methods</b></td>
    </tr>
    <tr>
        <td><a href="#device-getConn"><span class="type">int</span> getConn()</a></td>
        <td><a href="#device-getConn">Return device connector.</a></td>
    </tr>
</table>

### Methods

<h4 id="inputDevice-getState"><span class="type">int</span> getState()</h4>

Returns the 'state' for universal input devices. For digital devices, the state is
returned, for analog devices, the analog value is returned and for counters the
current step count is returned.

<h4 id="inputDevice-extendRange"><span class="type">void</span> extendRange(<span class="type">unsigned int</span> mode)</h4>

Sets the inputs detection range. Pass *0* for normal detection range (0 - 5 V) and *1* for extended range (0 - 9 V).

| Parameter       | Description     |
| --------------- | --------------- |
| mode            | input range     |

## Switch

<h3> Extends InputDevice </h4>

Implementation of a generic [switch](devices.md#Switch).

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#switch-ctor">Switch(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</a></td>
        <td><a href="#switch-ctor">Constructor</a></td>
    </tr>
    <tr>
        <td colspan="2" style="text-align:center;"><b>Inherited Methods</b></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-getState"><span class="type">int</span> getState()</a></td>
        <td><a href="#inputDevice-getState">Return value or state.</a></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-extendRange"><span class="type">void</span> extendRange(<span class="type">unsigned int</span> mode)</a></td>
        <td><a href="#inputDevice-extendRange">Set input range mode.</a></td>
    </tr>
    <tr>
        <td><a href="#device-getConn"><span class="type">int</span> getConn()</a></td>
        <td><a href="#device-getConn">Return device connector.</a></td>
    </tr>
</table>

### Methods

<h4 id="switch-ctor">Switch(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</h4>

Constructor for the Switch class. Takes a reference to a TXT instance and an input pin number as arguments.
For the switch instance to be usable, one has to call the <a href="#txt-update_config">*update_config*</a> method on the TXT.

*Note*: The pin number starts at 1!

| Parameter       | Description     |
| --------------- | --------------- |
| txt             | reference to TXT object |
| input           | pin number [*1-8*] |

## Digital

<h3> Extends InputDevice </h4>

Implementation of a generic [digital sensor](devices.md#digital).

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#digital-ctor">Digital(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</a></td>
        <td><a href="#digital-ctor">Constructor</a></td>
    </tr>
    <tr>
        <td colspan="2" style="text-align:center;"><b>Inherited Methods</b></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-getState"><span class="type">int</span> getState()</a></td>
        <td><a href="#inputDevice-getState">Return value or state.</a></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-extendRange"><span class="type">void</span> extendRange(<span class="type">unsigned int</span> mode)</a></td>
        <td><a href="#inputDevice-extendRange">Set input range mode.</a></td>
    </tr>
    <tr>
        <td><a href="#device-getConn"><span class="type">int</span> getConn()</a></td>
        <td><a href="#device-getConn">Return device connector.</a></td>
    </tr>
</table>

### Methods

<h4 id="digital-ctor">Digital(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</h4>

Constructor for the Digital class. Takes a reference to a TXT instance and an input pin number as arguments.
For the digital instance to be usable, one has to call the <a href="#txt-update_config">*update_config*</a> method on the TXT.

*Note*: The pin number starts at 1!

| Parameter       | Description     |
| --------------- | --------------- |
| txt             | reference to TXT object |
| input           | pin number [*1-8*] |

## Resistor

<h3> Extends InputDevice </h4>

Implementation of a generic [resistor](devices.md#resistor).

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#resistor-ctor">Resistor(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</a></td>
        <td><a href="#resistor-ctor">Constructor</a></td>
    </tr>
    <tr>
        <td><a href="#resistor-getResistance"><span class="type">int</span> getResistance()</a></td>
        <td><a href="#resistor-getResistance">Return resistance.</a></td>
    </tr>
    <tr>
        <td colspan="2" style="text-align:center;"><b>Inherited Methods</b></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-getState"><span class="type">int</span> getState()</a></td>
        <td><a href="#inputDevice-getState">Return value or state.</a></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-extendRange"><span class="type">void</span> extendRange(<span class="type">unsigned int</span> mode)</a></td>
        <td><a href="#inputDevice-extendRange">Set input range mode.</a></td>
    </tr>
    <tr>
        <td><a href="#device-getConn"><span class="type">int</span> getConn()</a></td>
        <td><a href="#device-getConn">Return device connector.</a></td>
    </tr>
</table>

### Methods

<h4 id="resistor-ctor">Resistor(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</h4>

Constructor for the Resistor class. Takes a reference to a TXT instance and an input pin number as arguments.
For the resistor instance to be usable, one has to call the <a href="#txt-update_config">*update_config*</a> method on the TXT.

*Note*: The pin number starts at 1!

| Parameter       | Description     |
| --------------- | --------------- |
| txt             | reference to TXT object |
| input           | pin number [*1-8*] |

<h4 id="resistor-getResistance"><span class="type">int</span> getResistance()</h4>

Calculates and returns the resistance in *Ω*.

## Voltmeter

<h3> Extends InputDevice </h4>

Implementation of a generic [voltmeter](devices.md#voltmeter).

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#voltmeter-ctor">Voltmeter(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</a></td>
        <td><a href="#voltmeter-ctor">Constructor</a></td>
    </tr>
    <tr>
        <td><a href="#voltmeter-getVoltage"><span class="type">int</span> getVoltage()</a></td>
        <td><a href="#voltmeter-getVoltage">Return voltage.</a></td>
    </tr>
    <tr>
        <td colspan="2" style="text-align:center;"><b>Inherited Methods</b></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-getState"><span class="type">int</span> getState()</a></td>
        <td><a href="#inputDevice-getState">Return value or state.</a></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-extendRange"><span class="type">void</span> extendRange(<span class="type">unsigned int</span> mode)</a></td>
        <td><a href="#inputDevice-extendRange">Set input range mode.</a></td>
    </tr>
    <tr>
        <td><a href="#device-getConn"><span class="type">int</span> getConn()</a></td>
        <td><a href="#device-getConn">Return device connector.</a></td>
    </tr>
</table>

### Methods

<h4 id="voltmeter-ctor">Voltmeter(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</h4>

Constructor for the Voltmeter class. Takes a reference to a TXT instance and an input pin number as arguments.
For the voltmeter instance to be usable, one has to call the <a href="#txt-update_config">*update_config*</a> method on the TXT.

*Note*: The pin number starts at 1!

| Parameter       | Description     |
| --------------- | --------------- |
| txt             | reference to TXT object |
| input           | pin number [*1-8*] |

<h4 id="voltmeter-getVoltage"><span class="type">int</span> getVoltage()</h4>

Returns the voltage in *mV*.

## Ultrasonic

<h3> Extends InputDevice </h4>

Implementation of fischertechnik's [ultrasonic distance sensor](devices.md#ultrasonic).

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#ultrasonic-ctor">Ultrasonic(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</a></td>
        <td><a href="#ultrasonic-ctor">Constructor</a></td>
    </tr>
    <tr>
        <td><a href="#ultrasonic-getDistance"><span class="type">int</span> getDistance()</a></td>
        <td><a href="#ultrasonic-getDistance">Return distance.</a></td>
    </tr>
    <tr>
        <td colspan="2" style="text-align:center;"><b>Inherited Methods</b></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-getState"><span class="type">int</span> getState()</a></td>
        <td><a href="#inputDevice-getState">Return value or state.</a></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-extendRange"><span class="type">void</span> extendRange(<span class="type">unsigned int</span> mode)</a></td>
        <td><a href="#inputDevice-extendRange">Set input range mode.</a></td>
    </tr>
    <tr>
        <td><a href="#device-getConn"><span class="type">int</span> getConn()</a></td>
        <td><a href="#device-getConn">Return device connector.</a></td>
    </tr>
</table>

### Methods

<h4 id="ultrasonic-ctor">Ultrasonic(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</h4>

Constructor for the Ultrasonic class. Takes a reference to a TXT instance and an input pin number as arguments.
For the ultrasonic instance to be usable, one has to call the <a href="#txt-update_config">*update_config*</a> method on the TXT.

*Note*: The pin number starts at 1!

| Parameter       | Description     |
| --------------- | --------------- |
| txt             | reference to TXT object |
| input           | pin number [*1-8*] |

<h4 id="ultrasonic-getDistance"><span class="type">int</span> getDistance()</h4>

Returns the current distance in *cm*.

## NCTTermistor

<h3> Extends InputDevice </h4>

Implementation of the fischertechnik 1,5 kΩ [NTC](devices.md#ntc-thermistor).

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#ntc-ctor">NCTTermistor(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</a></td>
        <td><a href="#ntc-ctor">Constructor</a></td>
    </tr>
    <tr>
        <td><a href="#ntc-getTemperature"><span class="type">int</span> getTemperature()</a></td>
        <td><a href="#ntc-getTemperature">Return temperature.</a></td>
    </tr>
    <tr>
        <td><a href="#ntc-getResistance"><span class="type">int</span> getResistance()</a></td>
        <td><a href="#ntc-getResistance">Return resistance.</a></td>
    </tr>
    <tr>
        <td colspan="2" style="text-align:center;"><b>Inherited Methods</b></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-getState"><span class="type">int</span> getState()</a></td>
        <td><a href="#inputDevice-getState">Return value or state.</a></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-extendRange"><span class="type">void</span> extendRange(<span class="type">unsigned int</span> mode)</a></td>
        <td><a href="#inputDevice-extendRange">Set input range mode.</a></td>
    </tr>
    <tr>
        <td><a href="#device-getConn"><span class="type">int</span> getConn()</a></td>
        <td><a href="#device-getConn">Return device connector.</a></td>
    </tr>
</table>

### Methods

<h4 id="ntc-ctor">NCTTermistor(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</h4>

Constructor for the NCTTermistor class. Takes a reference to a TXT instance and an input pin number as arguments.
For the ncttermistor instance to be usable, one has to call the <a href="#txt-update_config">*update_config*</a> method on the TXT.

*Note*: The pin number starts at 1!

| Parameter       | Description     |
| --------------- | --------------- |
| txt             | reference to TXT object |
| input           | pin number [*1-8*] |

<h4 id="ntc-getTemperature"><span class="type">int</span> getTemperature()</h4>

Calculates and returns the temperature in *°C* for the fischertechnik 1,5 *kΩ* NTC using the beta-model.

*Note*: This calculation provides correct results for **THIS** NTC only. For different thermistors,
the user must implement their own function to calculate the temperature from the resistance.

<h4 id="ntc-getResistance"><span class="type">int</span> getResistance()</h4>

Calculates and returns the resistance in *Ω*.

## ColorSensor

<h3> Extends InputDevice </h4>

Implementation of the fischertechnik [color sensor](devices.md#colorsensor).

*Note*: The color sensor does NOT implement a special functions to return the color;
use <a href="#inputDevice-getState">*getState()*</a> to obtain the analog value in *mV*.

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#colorSensor-ctor">ColorSensor(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</a></td>
        <td><a href="#colorSensor-ctor">Constructor</a></td>
    </tr>
    <tr>
        <td colspan="2" style="text-align:center;"><b>Inherited Methods</b></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-getState"><span class="type">int</span> getState()</a></td>
        <td><a href="#inputDevice-getState">Return value or state.</a></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-extendRange"><span class="type">void</span> extendRange(<span class="type">unsigned int</span> mode)</a></td>
        <td><a href="#inputDevice-extendRange">Set input range mode.</a></td>
    </tr>
    <tr>
        <td><a href="#device-getConn"><span class="type">int</span> getConn()</a></td>
        <td><a href="#device-getConn">Return device connector.</a></td>
    </tr>
</table>

### Methods

<h4 id="colorSensor-ctor">ColorSensor(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</h4>

Constructor for the ColorSensor class. Takes a reference to a TXT instance and an input pin number as arguments.
For the color sensor instance to be usable, one has to call the <a href="#txt-update_config">*update_config*</a> method on the TXT.

*Note*: The pin number starts at 1!

| Parameter       | Description     |
| --------------- | --------------- |
| txt             | reference to TXT object |
| input           | pin number [*1-8*] |

## TrailFollower

<h3> Extends InputDevice </h4>

Implenentation of fischertechnik's [trail sensor](devices.md#trailfollower).

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#trailFollower-ctor">TrailFollower(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</a></td>
        <td><a href="#trailFollower-ctor">Constructor</a></td>
    </tr>
    <tr>
        <td colspan="2" style="text-align:center;"><b>Inherited Methods</b></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-getState"><span class="type">int</span> getState()</a></td>
        <td><a href="#inputDevice-getState">Return value or state.</a></td>
    </tr>
    <tr>
        <td><a href="#inputDevice-extendRange"><span class="type">void</span> extendRange(<span class="type">unsigned int</span> mode)</a></td>
        <td><a href="#inputDevice-extendRange">Set input range mode.</a></td>
    </tr>
    <tr>
        <td><a href="#device-getConn"><span class="type">int</span> getConn()</a></td>
        <td><a href="#device-getConn">Return device connector.</a></td>
    </tr>
</table>

### Methods

<h4 id="trailFollower-ctor">ColorSensor(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</h4>

Constructor for the TrailFollower class. Takes a reference to a TXT instance and an input pin number as arguments.
For the trail follower instance to be usable, one has to call the <a href="#txt-update_config">*update_config*</a> method on the TXT.

*Note*: The pin number starts at 1!

| Parameter       | Description     |
| --------------- | --------------- |
| txt             | reference to TXT object |
| input           | pin number [*1-8*] |

## Counter

<h3> Extends Device </h4>

Implementation of a fast [counter](devices.md#counter) device.

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#counter-ctor">Counter(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</a></td>
        <td><a href="#counter-ctor">Constructor</a></td>
    </tr>
    <tr>
        <td><a href="#counter-getState"><span class="type">int</span> getState()</a></td>
        <td><a href="#counter-getState">Return counter state.</a></td>
    </tr>
    <tr>
        <td><a href="#counter-getDistance"><span class="type">int</span> getDistance()</a></td>
        <td><a href="#counter-getDistance">Return distance.</a></td>
    </tr>
    <tr>
        <td><a href="#counter-reset"><span class="type">void</span> reset()</a></td>
        <td><a href="#counter-reset">Reset counter.</a></td>
    </tr>
    <tr>
        <td colspan="2" style="text-align:center;"><b>Inherited Methods</b></td>
    </tr>
    <tr>
        <td><a href="#device-getConn"><span class="type">int</span> getConn()</a></td>
        <td><a href="#device-getConn">Return device connector.</a></td>
    </tr>
</table>

### Methods

<h4 id="counter-ctor">Counter(<span class="type">TXT &</span>txt, <span class="type">int</span> input)</h4>

Constructor for the Counter class. Takes a reference to a TXT instance and an input pin number as arguments.
For the counter instance to be usable, one has to call the <a href="#txt-update_config">*update_config*</a> method on the TXT.

*Note*: The pin number starts at 1!

| Parameter       | Description     |
| --------------- | --------------- |
| txt             | reference to TXT object |
| input           | pin number [*1-4*] |

<h4 id="counter-getState"><span class="type">int</span> getState()</h4>

Returns the counter's state. Returns *0* if the switch is pressed (cuircit is closed) and *1* if the
switch is released (cuircit is open).

<h4 id="counter-getDistance"><span class="type">int</span> getDistance()</h4>

Returns the distance. The distance is the number of pulses (counts) since the last reset.

<h4 id="counter-reset"><span class="type">int</span> reset()</h4>

Resets the count number.

*Note*: This reset is not in effect immediately since this function requires communication with the M4.

## Lamp

<h3> Extends Device </h4>

Implementation of an [output](devices.md#output-lamp) device.

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#lamp-ctor">Lamp(<span class="type">TXT &</span>txt, <span class="type">int</span> output)</a></td>
        <td><a href="#lamp-ctor">Constructor</a></td>
    </tr>
    <tr>
        <td><a href="#lamp-setBrightness"><span class="type">void</span> setBrightness(<span class="type">unsigned int</span> brightness)</a></td>
        <td><a href="#lamp-setBrightness">Set output (brightness) to new value.</a></td>
    </tr>
    <tr>
        <td colspan="2" style="text-align:center;"><b>Inherited Methods</b></td>
    </tr>
    <tr>
        <td><a href="#device-getConn"><span class="type">int</span> getConn()</a></td>
        <td><a href="#device-getConn">Return device connector.</a></td>
    </tr>
</table>

### Methods

<h4 id="lamp-ctor">Lamp(<span class="type">TXT &</span>txt, <span class="type">int</span> output)</h4>

Constructor for the Lamp class. Takes a reference to a TXT instance and an output pin number as arguments.
For the lamp instance to be usable, one has to call the <a href="#txt-update_config">*update_config*</a> method on the TXT.

*Note*: The pin number starts at 1!

| Parameter       | Description     |
| --------------- | --------------- |
| txt             | reference to TXT object |
| output          | pin number [*1-8*] |

<h4 id="lamp-setBrightness"><span class="type">void</span> setBrightness(<span class="type">unsigned int</span> brightness)</h4>

Sets the PWM value (brightness) for outputs.

| Parameter       | Description     |
| --------------- | --------------- |
| brightness      | new PWM value [*0, 512*] |

## Servo

<h3> Extends Device </h4>

Implementation of a [servo motor](devices.md#servo).

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#servo-ctor">Servo(<span class="type">TXT &</span>txt, <span class="type">int</span> output)</a></td>
        <td><a href="#servo-ctor">Constructor</a></td>
    </tr>
    <tr>
        <td><a href="#servo-setPwm"><span class="type">void</span> setPwm(<span class="type">int</span> pwm)</a></td>
        <td><a href="#servo-setPwm">Set the PWM value.</a></td>
    </tr>
    <tr>
        <td colspan="2" style="text-align:center;"><b>Inherited Methods</b></td>
    </tr>
    <tr>
        <td><a href="#device-getConn"><span class="type">int</span> getConn()</a></td>
        <td><a href="#device-getConn">Return device connector.</a></td>
    </tr>
</table>

### Methods

<h4 id="servo-ctor">Servo(<span class="type">TXT &</span>txt, <span class="type">int</span> output)</h4>

Constructor for the Servo class. Takes a reference to a TXT instance and an output pin number as arguments.
For the servo instance to be usable, one has to call the <a href="#txt-update_config">*update_config*</a> method on the TXT.

*Note*: The pin number starts at 1!

| Parameter       | Description     |
| --------------- | --------------- |
| txt             | reference to TXT object |
| output          | pin number [*1-3*] |

<h4 id="servo-setPwm"><span class="type">void</span> setPwm(<span class="type">int</span> pwm)</h4>

Sets the PWM value for servo. PWM = *256* sets the servo to its central position.

| Parameter       | Description     |
| --------------- | --------------- |
| pwm             | new PWM value [*0, 512*] |

## MotorDevice

<h3> Extends Device </h4>

Base class for motors.

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#motor-setSpeed"><span class="type">void</span> setSpeed(<span class="type">int</span> speed)</a></td>
        <td><a href="#motor-setSpeed">Set new motor speed.</a></td>
    </tr>
    <tr>
        <td><a href="#motor-startSpeed"><span class="type">void</span> startSpeed(<span class="type">int</span> speed)</a></td>
        <td><a href="#motor-startSpeed">Start motor with new speed.</a></td>
    </tr>
    <tr>
        <td><a href="#motor-stop"><span class="type">void</span> stop()</a></td>
        <td><a href="#motor-stop">Stop motor immediately.</a></td>
    </tr>
    <tr>
        <td><a href="#motor-getMotor"><span class="type">int</span> getMotor()</a></td>
        <td><a href="#motor-getMotor">Return motor number (0-3).</a></td>
    </tr>
    <tr>
        <td><a href="#motor-coast"><span class="type">void</span> coast()</a></td>
        <td><a href="#motor-coast">Set motor in coast mode.</a></td>
    </tr>
    <tr>
        <td colspan="2" style="text-align:center;"><b>Inherited Methods</b></td>
    </tr>
    <tr>
        <td><a href="#device-getConn"><span class="type">int</span> getConn()</a></td>
        <td><a href="#device-getConn">Return device connector.</a></td>
    </tr>
</table>

### Methods:

<h4 id="motor-setSpeed"><span class="type">void</span> setSpeed(<span class="type">int</span> speed)</h4>

Sets a new speed value for the motor but **DOES NOT** start the motor.

| Parameter       | Description     |
| --------------- | --------------- |
| speed           | new speed value [*-512, 512*] |

<h4 id="motor-startSpeed"><span class="type">void</span> startSpeed(<span class="type">int</span> speed)</h4>

Starts the motor immediately at new speed.

| Parameter       | Description     |
| --------------- | --------------- |
| speed           | new speed value [*-512, 512*] |

<h4 id="motor-stop"><span class="type">void</span> stop()</h4>

Stops the motor immediately.

<h4 id="motor-getMotor"><span class="type">int</span> getMotor()</h4>

Returns the motor number [*0-3*].

<h4 id="motor-coast"><span class="type">void</span> coast()</h4>

Sets the motor in coast mode. This will not stop the motor immediately, but it will be turned off
with the next update cycle of the M4.

## Motor

<h3> Extends MotorDevice </h4>

Implementation of a regular [motor](devices.md#motor).

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#motor-ctor">Motor(<span class="type">TXT &</span>txt, <span class="type">int</span> output)</a></td>
        <td><a href="#motor-ctor">Constructor</a></td>
    </tr>
    <tr>
        <td colspan="2" style="text-align:center;"><b>Inherited Methods</b></td>
    </tr>
    <tr>
        <td><a href="#motor-setSpeed"><span class="type">void</span> setSpeed(<span class="type">int</span> speed)</a></td>
        <td><a href="#motor-setSpeed">Set new motor speed.</a></td>
    </tr>
    <tr>
        <td><a href="#motor-startSpeed"><span class="type">void</span> startSpeed(<span class="type">int</span> speed)</a></td>
        <td><a href="#motor-startSpeed">Start motor with new speed.</a></td>
    </tr>
    <tr>
        <td><a href="#motor-stop"><span class="type">void</span> stop()</a></td>
        <td><a href="#motor-stop">Stop motor immediately.</a></td>
    </tr>
    <tr>
        <td><a href="#motor-getMotor"><span class="type">int</span> getMotor()</a></td>
        <td><a href="#motor-getMotor">Return motor number (0-3).</a></td>
    </tr>
    <tr>
        <td><a href="#motor-coast"><span class="type">void</span> coast()</a></td>
        <td><a href="#motor-coast">Set motor in coast mode.</a></td>
    </tr>
    <tr>
        <td><a href="#device-getConn"><span class="type">int</span> getConn()</a></td>
        <td><a href="#device-getConn">Return device connector.</a></td>
    </tr>
</table>

### Methods

<h4 id="motor-ctor">Motor(<span class="type">TXT &</span>txt, <span class="type">int</span> output)</h4>

Constructor for the Motor class. Takes a reference to a TXT instance and an output pin number as arguments.
For the motor instance to be usable, one has to call the <a href="#txt-update_config">*update_config*</a> method on the TXT.

*Note*: The pin number starts at 1!

| Parameter       | Description     |
| --------------- | --------------- |
| txt             | reference to TXT object |
| output          | pin number [*1-4*] |

## Encoder

<h3> Extends MotorDevice </h4>

Implementation of an [encoder motor](devices.md#encoder).

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#encoder-ctor">Encoder(<span class="type">TXT &</span>txt, <span class="type">int</span> output)</a></td>
        <td><a href="#encoder-ctor">Constructor</a></td>
    </tr>
    <tr>
        <td><a href="#encoder-startDistance1"><span class="type">void</span> startDistance(<span class="type">int</span> distance, <span class="type">Encoder</span> *e = 0)</a></td>
        <td><a href="#encoder-startDistance1">Start motor running for set distance.</a></td>
    </tr>
    <tr>
        <td><a href="#encoder-startDistance2"><span class="type">void</span> startDistance(<span class="type">int</span> distance, <span class="type">int</span> mask)</a></td>
        <td><a href="#encoder-startDistance2">Start up to 4 motors running synchronous for set distance.</a></td>
    </tr>
    <tr>
        <td><a href="#encoder-stop"><span class="type">void</span> stop(<span class="type">int</span> mask)</a></td>
        <td><a href="#encoder-stop">Stop up to 4 motors immediately.</a></td>
    </tr>
    <tr>
        <td><a href="#encoder-getCurrentDistance"><span class="type">int</span> getCurrentDistance()</a></td>
        <td><a href="#encoder-getCurrentDistance">Return the remaining distance.</a></td>
    </tr>
    <tr>
        <td><a href="#encoder-isRunning"><span class="type">bool</span> isRunning()</a></td>
        <td><a href="#encoder-isRunning">Return if the motor is still running.</a></td>
    </tr>
    <tr>
        <td colspan="2" style="text-align:center;"><b>Inherited Methods</b></td>
    </tr>
    <tr>
        <td><a href="#motor-setSpeed"><span class="type">void</span> setSpeed(<span class="type">int</span> speed)</a></td>
        <td><a href="#motor-setSpeed">Set new motor speed.</a></td>
    </tr>
    <tr>
        <td><a href="#motor-startSpeed"><span class="type">void</span> startSpeed(<span class="type">int</span> speed)</a></td>
        <td><a href="#motor-startSpeed">Start motor with new speed.</a></td>
    </tr>
    <tr>
        <td><a href="#motor-stop"><span class="type">void</span> stop()</a></td>
        <td><a href="#motor-stop">Stop motor immediately.</a></td>
    </tr>
    <tr>
        <td><a href="#motor-getMotor"><span class="type">int</span> getMotor()</a></td>
        <td><a href="#motor-getMotor">Return motor number (0-3).</a></td>
    </tr>
    <tr>
        <td><a href="#motor-coast"><span class="type">void</span> coast()</a></td>
        <td><a href="#motor-coast">Set motor in coast mode.</a></td>
    </tr>
    <tr>
        <td><a href="#device-getConn"><span class="type">int</span> getConn()</a></td>
        <td><a href="#device-getConn">Return device connector.</a></td>
    </tr>
</table>

### Methods

<h4 id="encoder-ctor">Encoder(<span class="type">TXT &</span>txt, <span class="type">int</span> output)</h4>

Constructor for the Encoder class. Takes a reference to a TXT instance and an output pin number as arguments.
The encoders counter has to be connected to the counter pin with the same number as the output
pin. For the encoder instance to be usable, one has to call the <a href="#txt-update_config">*update_config*</a> method on the TXT.

*Note*: The pin number starts at 1!

| Parameter       | Description     |
| --------------- | --------------- |
| txt             | reference to TXT object |
| output          | pin number [*1-4*] |

<h4 id="encoder-startDistance1"><span class="type">void</span> startDistance(<span class="type">int</span> distance, <span class="type">Encoder</span> *e = 0)</h4>

Starts the encoder immediately to run for the given distance. A pointer to a second encoder
instance can be passed optionally. If the second encoder is provided, both motors run
sychronously.

The speed at which the motor(s) run must be set in advance by calling the
<a href="#motor-setSpeed">*setSpeed*</a> method.

| Parameter       | Description     |
| --------------- | --------------- |
| distance        | distance in impulses |
| e               | optional pointer for 2nd encoder |

<h4 id="encoder-startDistance2"><span class="type">void</span> startDistance(<span class="type">int</span> distance, <span class="type">int</span> mask)</h4>

Starts the encoders immediately to run synchronously for the given distance. The
encoders to be controlled are specified by the bit mask. The lowest 4 bits are
used to control the motor. If the n-th bit is 1, the encoder connected at the n-th
motor pin will be controlled. If the n-th bit is 0, the motor is ignored.

The speed at which the motor(s) run must be set in advance by calling the
<a href="#motor-setSpeed">*setSpeed*</a> method.

| Parameter       | Description     |
| --------------- | --------------- |
| distance        | distance in impulses |
| mask            | bit mask of up to 4 encoder motors |

<h4 id="encoder-stop"><span class="type">void</span> stop(<span class="type">int</span> mask)</h4>

Stops all motors selected by the bit mask immediatly.

| Parameter       | Description     |
| --------------- | --------------- |
| mask            | bit mask of up to 4 encoder motors |

<h4 id="encoder-getCurrentDistance"><span class="type">int</span> getCurrentDistance()</h4>

Returns the remaining distance in impulses to finish the current action.

<h4 id="encoder-isRunning"><span class="type">bool</span> isRunning()</h4>

Returns whether or not the [encoder motor](devices.md#encoder) is currently running.

*Note*: This **DOES NOT** mean the motor's cureent speed is non-zero! It checks
whether or not the last motor command has been excecuted or not.

## TXT

Implementation of the TXT 4.0.

<table>
    <tr>
        <th>Method</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><a href="#txt-ctor1">TXT(<span class="type">const std::string &</span>host = "auto", <span class="type">int</span> port = 65000)</a></td>
        <td><a href="#txt-ctor1">Constructor</a></td>
    </tr>
    <tr>
        <td><a href="#txt-ctor2">TXT(<span class="type">TXT &</span>txt, <span class="type">int</span> slave)</a></td>
        <td><a href="#txt-ctor2">Constructor</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getName"><span class="type">std::string</span> getName()</a></td>
        <td><a href="#txt-getName">Return TXT's name.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getVersion"><span class="type">int</span> getVersion()</a></td>
        <td><a href="#txt-getVersion">Return TXT's version.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getFirmware"><span class="type">int</span> getFirmware()</a></td>
        <td><a href="#txt-getFirmware">Return TXT's firmware version.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-setMode"><span class="type">void</span> setMode(<span class="type">int</span> mode)</a></td>
        <td><a href="#txt-setMode">Set mode (single/master/slave).</a></td>
    </tr>
    <tr>
        <td><a href="#txt-setName"><span class="type">void</span> setName(<span class="type">const std::string &</span>name)</a></td>
        <td><a href="#txt-setName">Set new name.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getSlavesNumber"><span class="type">int</span> getSlavesNumber()</a></td>
        <td><a href="#txt-getSlavesNumber">Return number of slaves attached.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getSlaveUID"><span class="type">uint_32</span> getSlaveUID(<span class="type">int</span> number)</a></td>
        <td><a href="#txt-getSlaveUID">Return uid of selected slave.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getSlaveName"><span class="type">std::string</span> getSlaveName(<span class="type">int</span> number)</a></td>
        <td><a href="#txt-getSlaveName">Return name of selected slave.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getSlaveSerialNumber"><span class="type">std::string</span> getSlaveSerialNumber(<span class="type">int</span> number)</a></td>
        <td><a href="#txt-getSlaveName">Return serial number of selected slave.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getLamp"><span class="type">Lamp *</span>getLamp(<span class="type">int</span> output)</a></td>
        <td><a href="#txt-getLamp">Return Lamp instance.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getMotor"><span class="type">Motor *</span>getMotor(<span class="type">int</span> output)</a></td>
        <td><a href="#txt-getMotor">Return Motor instance.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getEncoder"><span class="type">Encoder *</span>getEncoder(<span class="type">int</span> output)</a></td>
        <td><a href="#txt-getEncoder">Return Lamp instance.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getServo"><span class="type">Servo *</span>getServo(<span class="type">int</span> output)</a></td>
        <td><a href="#txt-getServo">Return Servo instance.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getResistor"><span class="type">Resistor *</span>getResistor(<span class="type">int</span> input)</a></td>
        <td><a href="#txt-getResistor">Return Resistor instance.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getNCTTermistor"><span class="type">NCTTermistor *</span>getNCTTermistor(<span class="type">int</span> input)</a></td>
        <td><a href="#txt-getNCTTermistor">Return NCTTermistor instance.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getSwitch"><span class="type">Switch *</span>getSwitch(<span class="type">int</span> input)</a></td>
        <td><a href="#txt-getSwitch">Return Switch instance.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getDigital"><span class="type">Digital *</span>getDigital(<span class="type">int</span> input)</a></td>
        <td><a href="#txt-getDigital">Return Digital instance.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getVoltmeter"><span class="type">Voltmeter *</span>getVoltmeter<span class="type">int</span> input)</a></td>
        <td><a href="#txt-getVoltmeter">Return Voltmeter instance.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getColorSensor"><span class="type">ColorSensor *</span>getColorSensor(<span class="type">int</span> input)</a></td>
        <td><a href="#txt-getColorSensor">Return ColorSensor instance.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getTrailFollower"><span class="type">TrailFollower *</span>getTrailFollower(<span class="type">int</span> input)</a></td>
        <td><a href="#txt-getTrailFollower">Return TrailFollower instance.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getUltrasonic"><span class="type">Ultrasonic *</span>getUltrasonic(<span class="type">int</span> input)</a></td>
        <td><a href="#txt-getUltrasonic">Return Ultrasonic instance.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-getCounter"><span class="type">Counter *</span>getCounter(<span class="type">int</span> input)</a></td>
        <td><a href="#txt-getCounter">Return Counter instance.</a></td>
    </tr>
    <tr>
       <td><a href="#txt-update_config"><span class="type">void</span> update_config()</a></td>
        <td><a href="#txt-update_config">Update IO config.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-setBitrate"><span class="type">void</span> setBitrate(<span class="type">int</span> bitrate)</a></td>
        <td><a href="#txt-setBitrate">Set new CAN bitrate.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-setTerminator"><span class="type">void</span> setTerminator(<span class="type">int</span> mode)</a></td>
        <td><a href="#txt-setTerminator">Toggle CAN terminator.</a></td>
    </tr>
    <tr>
         <td><a href="#txt-powerDown"><span class="type">void</span> powerDown()</a></td>
        <td><a href="#txt-powerDown">Power down M4.</a></td>
    </tr>
    <tr>
        <td><a href="#txt-reset"><span class="type">void</span> reset()</a></td>
        <td><a href="#txt-reset">Reset M4.</a></td>
    </tr>
</table>

### Methods

<h4 id="txt-ctor1">TXT(<span class="type">const std::string &</span>host = "auto", <span class="type">int</span> port = 65000)</h4>

Constructor for the TXT class. The pararmeters *host* and *port* have default
arguments and don't need to be provided. As of now, they are discarded without
being used!

| Parameter       | Description     |
| --------------- | --------------- |
| host            | optional host string (has no usage) |
| port            | optional port number (has no usage) |

<h4 id="txt-ctor2">TXT(<span class="type">TXT &</span>txt, <span class="type">int</span> slave)</h4>

Constructor for the TXT class. Used to construct a slave TXT. Takes a reference to the master TXT and a slave number
as arguments.

*Note*: The slave number is *NOT* the number set in the settings of the controller!
The TXTs are numbered by the order they are connected to the network!

| Parameter       | Description     |
| --------------- | --------------- |
| txt             | reference to master TXT |
| slave           | slave number |

<h4 id="txt-getName"><span class="type">std::string</span> getName()</h4>

Returns the TXT name.

<h4 id="txt-getVersion"><span class="type">int</span> getVersion()</h4>

Returns the TXT version.

<h4 id="txt-getFirmware"><span class="type">int</span> getFirmware()</h4>

Returns the firmware version.

<h4 id="txt-setMode"><span class="type">void</span> setMode(<span class="type">int</span> mode)</h4>

Sets or changes the TXT's mode. Pass *0* for single mode, *1* for master mode
and *2* for slave mode (see [txt mode](c_fttypes.md#ft_txt_mode) enum).

| Parameter       | Description     |
| --------------- | --------------- |
| mode            | new TXT mode    |

<h4 id="txt-setName"><span class="type">void</span> setName(<span class="type">const std::string &</span>name)</h4>

Sets new name for the TXT. A name is a 16 character string. The name can shorter.

| Parameter       | Description     |
| --------------- | --------------- |
| name            | new name        |

<h4 id="txt-getSlavesNumber"><span class="type">int</span> getSlavesNumber()</h4>

Returns the number of slaves attached to this TXT.

<h4 id="txt-getSlaveUID"><span class="type">uint_32</span> getSlaveUID(<span class="type">int</span> number)</h4>

Returns the uid of the selected slave. Slave with the number *0* is the master TXT.

*Note*: The slave number is *NOT* the number set in the settings of the controller!
The TXTs are numbered by the order they are connected to the network!

| Parameter       | Description     |
| --------------- | --------------- |
| number          | slave number    |

<h4 id="txt-getSlaveName"><span class="type">std::string</span> getSlaveName(<span class="type">int</span> number)</h4>

Returns the name of the selected slave. Slave with the number *0* is the master TXT.

*Note*: The slave number is *NOT* the number set in the settings of the controller!
The TXTs are numbered by the order they are connected to the network!

| Parameter       | Description     |
| --------------- | --------------- |
| number          | slave number    |

<h4 id="txt-getSlaveSerialNumber"><span class="type">std::string</span> getSlaveSerialNumber(<span class="type">int</span> number)</h4>

Returns the serial number of the selected slave. Slave with the number *0* is the master TXT.

*Note*: The slave number is *NOT* the number set in the settings of the controller!
The TXTs are numbered by the order they are connected to the network!

| Parameter       | Description     |
| --------------- | --------------- |
| number          | slave number    |

<h4 id="txt-getLamp"><span class="type">Lamp *</span>getLamp(<span class="type">int</span> output)</h4>

Allocates a new [Lamp](#lamp) instance on the heap connected to the pin specified by *output* and returns the pointer.

*Note*: The instance is *NOT* allocated as a smart pointer! To avoid memory leaks, you have to delete the pointer
manually when it's no longer needed.

| Parameter       | Description     |
| --------------- | --------------- |
| output          | output pin number [*1-8*] |

<h4 id="txt-getMotor"><span class="type">Motor *</span>getMotor(<span class="type">int</span> output)</h4>

Allocates a new [Motor](#motor) instance on the heap connected to the pin specified by *output* and returns the pointer.

*Note*: The instance is *NOT* allocated as a smart pointer! To avoid memory leaks, you have to delete the pointer
manually when it's no longer needed.

| Parameter       | Description     |
| --------------- | --------------- |
| output          | motor pin number [*1-4*] |

<h4 id="txt-getEncoder"><span class="type">Encoder *</span>getEncoder(<span class="type">int</span> output)</h4>

Allocates a new [Encoder](#encoder) instance on the heap connected to the pin specified by *output* and returns the pointer.
The counter must be connected to the same pin number as the motor. (e.g. motor connected to M1, counter connected to C1).

*Note*: The instance is *NOT* allocated as a smart pointer! To avoid memory leaks, you have to delete the pointer
manually when it's no longer needed.

| Parameter       | Description     |
| --------------- | --------------- |
| output          | motor & counter pin number [*1-4*] |

<h4 id="txt-getServo"><span class="type">Servo *</span>getServo(<span class="type">int</span> output)</h4>

Allocates a new [Servo](#servo) instance on the heap connected to the pin specified by *output* and returns the pointer.

*Note*: The instance is *NOT* allocated as a smart pointer! To avoid memory leaks, you have to delete the pointer
manually when it's no longer needed.

| Parameter       | Description     |
| --------------- | --------------- |
| output          | servo pin number [*1-3*] |

<h4 id="txt-getResistor"><span class="type">Resistor *</span>getResistor(<span class="type">int</span> input)</h4>

Allocates a new [Resistor](#resistor) instance on the heap connected to the pin specified by *input* and returns the pointer.

*Note*: The instance is *NOT* allocated as a smart pointer! To avoid memory leaks, you have to delete the pointer
manually when it's no longer needed.

| Parameter       | Description     |
| --------------- | --------------- |
| input           | universal input pin number [*1-8*] |

<h4 id="txt-getNCTTermistor"><span class="type">NCTTermistor *</span>getNCTTermistor(<span class="type">int</span> input)</h4>

Allocates a new [NCTTermistor](#ncttermistor) instance on the heap connected to the pin specified
by *input* and returns the pointer.

*Note*: The instance is *NOT* allocated as a smart pointer! To avoid memory
leaks, you have to delete the pointer manually when it's no longer needed.

| Parameter       | Description     |
| --------------- | --------------- |
| input           | universal input pin number [*1-8*] |

<h4 id="txt-getSwitch"><span class="type">Switch *</span>getSwitch(<span class="type">int</span> input)</h4>

Allocates a new [Switch](#switch) instance on the heap connected to the pin specified by
*input* and returns the pointer.

*Note*: The instance is *NOT* allocated as a smart pointer! To avoid memory
leaks, you have to delete the pointer manually when it's no longer needed.

| Parameter       | Description     |
| --------------- | --------------- |
| input           | universal input pin number [*1-8*] |

<h4 id="txt-getDigital"><span class="type">Digital *</span>getDigital(<span class="type">int</span> input)</h4>

Allocates a new [Digital](#digital) instance on the heap connected to the pin specified by
*input* and returns the pointer.

*Note*: The instance is *NOT* allocated as a smart pointer! To avoid memory
leaks, you have to delete the pointer manually when it's no longer needed.

| Parameter       | Description     |
| --------------- | --------------- |
| input           | universal input pin number [*1-8*] |

<h4 id="txt-getVoltmeter"><span class="type">Voltmeter *</span>getVoltmeter<span class="type">int</span> input)</h4>

Allocates a new [Voltmeter](#voltmeter) instance on the heap connected to the pin specified
by *input* and returns the pointer.

*Note*: The instance is *NOT* allocated as a smart pointer! To avoid memory
leaks, you have to delete the pointer manually when it's no longer needed.

| Parameter       | Description     |
| --------------- | --------------- |
| input           | universal input pin number [*1-8*] |

<h4 id="txt-getColorSensor"><span class="type">ColorSensor *</span>getColorSensor(<span class="type">int</span> input)</h4>

Allocates a new [ColorSensor](#colorsensor) instance on the heap connected to the pin specified
by *input* and returns the pointer.

*Note*: The instance is *NOT* allocated as a smart pointer! To avoid memory
leaks, you have to delete the pointer manually when it's no longer needed.

| Parameter       | Description     |
| --------------- | --------------- |
| input           | universal input pin number [*1-8*] |

<h4 id="txt-getTrailFollower"><span class="type">TrailFollower *</span>getTrailFollower(<span class="type">int</span> input)</h4>

Allocates a new [TrailFollower](#trailfollower) instance on the heap connected to the pin
specified by *input* and returns the pointer.

*Note*: The instance is *NOT* allocated as a smart pointer! To avoid memory
leaks, you have to delete the pointer manually when it's no longer needed.

| Parameter       | Description     |
| --------------- | --------------- |
| input           | universal input pin number [*1-8*] |

<h4 id="txt-getUltrasonic"><span class="type">Ultrasonic *</span>getUltrasonic(<span class="type">int</span> input)</h4>

Allocates a new [Ultrasonic](#ultrasonic) instance on the heap connected to the pin specified
by *input* and returns the pointer.

*Note*: The instance is *NOT* allocated as a smart pointer! To avoid memory
leaks, you have to delete the pointer manually when it's no longer needed.

| Parameter       | Description     |
| --------------- | --------------- |
| input           | universal input pin number [*1-8*] |

<h4 id="txt-getCounter"><span class="type">Counter *</span>getCounter(<span class="type">int</span> input)</h4>

Allocates a new [Counter](#counter) instance on the heap connected to the pin specified by
*input* and returns the pointer.

*Note*: The instance is *NOT* allocated as a smart pointer! To avoid memory
leaks, you have to delete the pointer manually when it's no longer needed.

| Parameter       | Description     |
| --------------- | --------------- |
| input           | counter pin number [*1-4*] |

<h4 id="txt-update_config"><span class="type">void</span> update_config()</h4>

Updates the TXT's input/output configuration. This function must be called
after allocating new sensors and actuators for them to become usable. Since
this functions requires communication with the M4, the update is not in effect
immediatly after the function returns, so a sleep might be used to make sure
the peripheral is usuable. For updating the master TXT, 10 *ms* is sufficient,
updating slave TXT takes up to 70 *ms*.

<h4 id="txt-setBitrate"><span class="type">void</span> setBitrate(<span class="type">int</span> bitrate)</h4>

Sets a new CAN bitrate.

| Parameter       | Description     |
| --------------- | --------------- |
| bitrate         | new CAN bitrate (in Hz) |

<h4 id="txt-setTerminator"><span class="type">void</span> setTerminator(<span class="type">int</span> mode)</h4>

Toggels whether or not to use a termitator for FDCAN.  
mode = *0* disabels the terminator, mode = *1* enabels it.

| Parameter       | Description     |
| --------------- | --------------- |
| mode            | new mode        |

<h4 id="txt-powerDown"><span class="type">void</span> powerDown()</h4>

Powers down the M4.

<h4 id="txt-reset"><span class="type">void</span> reset()</h4>

Resets the M4. As of now, this method does nothing.