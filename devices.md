<style>
    table {
        width: 100%;
    }
</style>

# Devices

Devices are the representation of actuators and sensors attached to the TXT and the TXT itself.  
For the C interface, the header [ftalloc.h](c_allocators.md) defines functions
to allocate and deallocate the devices while the header [ftop.h](c_operations.md)
implements their functionalities.
The C++ interface implements the devices as [classes](cpp_classes.md).

| Devices                                 |
| --------------------------------------- |
| [**Inputs**](#inputs---generic)         |
| [      Switch](#switch)                 |
| [      Digital](#digital)               |
| [      Resistor](#resistor)             |
| [      Voltmeter](#voltmeter)           |
| [      Ultrasonic](#ultrasonic)         |
| [      NTC-Thermistor](#ntc-thermistor) |
| [      TrailFollower](#trailfollower)   |
| [      ColorSensor](#colorsensor)       |
| [**Counter**](#counter)                 |
| [**Output**](#output)                   |
| [**Motors**](#motors)                   |
| [      Motor](#motor)                   |
| [      Encoder](#encoder)               |
| [**Servo**](#servo)                     |

## TXT

Implementation of the TXT 4.0 controller itself.

## Inputs - Generic

The universal input connectors allow a large variety of different sensors to be
attached. Each input can be configured by specifying a measurement mode and the
resolution.

Measurement modes:
| Mode         | Description |
| ------------ | ----------- |
| *active*     | TXT measures an externally applied voltage.|
| *passive*    | TXT measures the resistance.               |
| *ultrasonic* | fischertechnik's ultrasonic sensor uses a special protocol to transmit the distance to the TXT.|

Resolutions:
| Mode      | Values              |
| --------- | ------------------- |
| *analog*  | 0-4096 (12-bit ADC) |
| *digital* | 0 or 1              |

### Switch

A switch measures whether the circuit is open or closed. It returns *true* if
the circuit is closed (the switch is pressed) and *false* if the circuit is open
(the switch is not pressed).

<table>
    <tr>
        <th>Connectors:</th>
        <td colspan="2" style="text-align:center;"><i>I1 - I8, C1 - C4</i></td>
    </tr>
    <tr>
        <th>Configuration:</th>
        <td>passive</td>
        <td>digital</td>
    </tr>
</table>

Example: switch, light barrier, reed contact

### Digital

Detects whether a voltage is applied or not. Returns *true* if a voltage is
applied and *false* if no voltage is applied.

<table>
    <tr>
        <th>Connectors:</th>
        <td colspan="2" style="text-align:center;"><i>I1 - I8</i></td>
    </tr>
    <tr>
        <th>Configuration:</th>
        <td>active</td>
        <td>digital</td>
    </tr>
</table>

Example: trail sensor

### Resistor

Measures the component's resistance in *Ω*.

<table>
    <tr>
        <th>Connectors:</th>
        <td colspan="2" style="text-align:center;"><i>I1 - I8</i></td>
    </tr>
    <tr>
        <th>Configuration:</th>
        <td>passive</td>
        <td>analog</td>
    </tr>
</table>

Example: resistor, photoresistor, potentiometer

### Voltmeter

Measures the externally applied voltage in *mV*.

<table>
    <tr>
        <th>Connectors:</th>
        <td colspan="2" style="text-align:center;"><i>I1 - I8</i></td>
    </tr>
    <tr>
        <th>Configuration:</th>
        <td>active</td>
        <td>analog</td>
    </tr>
</table>

Example: power supplies like batteries etc.

## Inputs - Specialized

Besides the generic devices that can be used to implement various custom sensors,
the interface offers specialized devices for the standard fischertechnik sensors.

### Ultrasonic

Measures the distance of a fischertechnik ultrasonic sensor.

<table>
    <tr>
        <th>Connectors:</th>
        <td colspan="2" style="text-align:center;"><i>I1 - I8</i></td>
    </tr>
    <tr>
        <th>Configuration:</th>
        <td>ultrasonic</td>
        <td>analog</td>
    </tr>
</table>

### NTC-Thermistor

Implementation of fischertechnik's 1,5 *kΩ* NTC on top of *Resistor*.

<table>
    <tr>
        <th>Connectors:</th>
        <td colspan="2" style="text-align:center;"><i>I1 - I8</i></td>
    </tr>
    <tr>
        <th>Configuration:</th>
        <td>passive</td>
        <td>analog</td>
    </tr>
</table>

### TrailFollower

Implementation of the trail sensor based on *Digital*.

*Note*: The fischertechnik trail sensor has two diodes for trail detection. Both
of them need to be initialized.

<table>
    <tr>
        <th>Connectors:</th>
        <td colspan="2" style="text-align:center;"><i>I1 - I8</i></td>
    </tr>
    <tr>
        <th>Configuration:</th>
        <td>active</td>
        <td>digital</td>
    </tr>
</table>

### ColorSensor

Implementation of the color sensor.

<table>
    <tr>
        <th>Connectors:</th>
        <td colspan="2" style="text-align:center;"><i>I1 - I8</i></td>
    </tr>
    <tr>
        <th>Configuration:</th>
        <td>active</td>
        <td>analog</td>
    </tr>
</table>

## Counter

Counters are digital input devices that count the number of changes between the
two states *1* and *0*. The detection rate is 1 *kHz*. The counter value is
incremented on the falling edge, when the state changes from *1* to *0*. Both
the counter value and the current state can be returned. The counter value can
also be resetted.

<table>
    <tr>
        <th>Connectors:</th>
        <td><i>C1 - C4</i></td>
    </tr>
</table>

Example: switch, encoder motor

## Output (Lamp)

Outputs (called *Lamp* by the interface) are actuators that are powerd by the
TXT. The power can be adjusted by PWM in the interval [*0, 512*]. The direction
of the current is fixed and cannot be changed.

<table>
    <tr>
        <th>Connectors:</th>
        <td><i>O1 - O8</i></td>
    </tr>
</table>

Example: LED, lamp, unidirectional motor, electromagnet, magnet valve

## Motors

Motors are actuators where the direction of the current can be changed. Like outputs,
the power supply is controlled by PWM using the interval [*-512, 512*].

<table>
    <tr>
        <th>Connectors:</th>
        <td><i>M1 - M4</i></td>
    </tr>
</table>

### Motor

The standard motor offers an interface to start and stop the motor and change
speed and direction.

### Encoder

The encoder motor combines a regular motor and a fast counter. This counter must
be connected to **C1 - C4**. This opens a large range of finer control options.
It allows the motor to move for a certain distance and further allows up to four
encoders to be synchronized.

## Servo

Servos can be connected to the S1 - S3 pins. The PWM control features the same
9 bit resolution [*0, 512*], where PWM = *256* is the central position).

<table>
    <tr>
        <th>Connectors:</th>
        <td><i>S1 - S3</i></td>
    </tr>
</table>