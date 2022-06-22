# ftop.h

This header defines functions that operate on devices.

|  Content                                                                  |
| ------------------------------------------------------------------------- |
| [**TXT functions**](#txt-functions)                                       |
| [      ftop_can_set_bitrate](#void-ftop_can_set_bitratevoid-device-int-speed)|
| [      ftop_get_finfo](#int-ftop_get_finfovoid-device-ft_faults-finfo)       |
| [      ftop_get_values](#int-ftop_get_valuesvoid-device-int-valuesft_max_inputs--ft_max_counters)|
| [      ftop_power_down](#void-ftop_power_downvoid-device)                   |
| [      ftop_reset](#void-ftop_resetvoid-device)                            |
| [      ftop_set_terminator](#void-ftop_set_terminatorvoid-device-int-mode)  |
| [      ftop_set_uid](#void-ftop_set_uidvoid-device-uint32_t-uid)             |
| [      ftop_update_config](#void-ftop_update_configvoid-device)             |
| [      ftop_wait_event](#int-ftop_wait_eventvoid-device-uint32_t-emask)      |
| [**Input & Counter functions**](#universal-input--counter-functions)      |
| [      ftop_get_distance](#int-ftop_get_distancevoid-device)                |
| [      ftop_get_resistance](#int-ftop_get_resistancevoid-device)            |
| [      ftop_get_state](#int-ftop_get_statevoid-device)                      |
| [      ftop_get_temperature](#int-ftop_get_temperaturevoid-device)          |
| [      ftop_get_voltage](#int-ftop_get_voltagevoid-device)                  |
| [      ftop_zero](#void-ftop_zerovoid-device)                              |
| [**Output & Servo functions**](#output--servo-functions)                  |
| [      ftop_get_pwm](#unsigned-int-ftop_get_pwmvoid-device)                 |
| [      ftop_set_brightness](#void-ftop_set_brightnessvoid-device-int-value) |
| [      ftop_set_pwm](#void-ftop_set_pwmvoid-device-int-value)               |
| [**Motor & Encoder functions**](#motor--encoder-functions)                |
| [      ftop_motor_coast](#void-ftop_motor_coastvoid-device-int-mask)        |
| [      ftop_motor_get_distance](#int-ftop_motor_get_distancevoid-device)     |
| [      ftop_motor_isruning](#bool-ftop_motor_isrunningvoid-device)          |
| [      ftop_motor_set_step_counter](#void-ftop_motor_set_step_countervoid-device-void-counter)|
| [      ftop_motor_set_speed](#void-ftop_motor_set_speedvoid-device-int-speed)|
| [      ftop_motor_start_distance](#void-ftop_motor_start_distancevoid-device-int-distance-void-device2)|
| [      ftop_motor_start_speed](#void-ftop_motor_start_speedvoid-device-int-speed)|
| [      ftop_motor_start_sync_distance](#void-ftop_motor_start_sync_distancevoid-device-int-distance-int-mask)|
| [      ftop_motor_stop](#void-ftop_motor_stopvoid-device)                   |
| [      ftop_motor_stop_sync](#void-ftop_motor_stop_syncvoid-device-int-mask) |



## TXT functions

### *void* ftop_can_set_bitrate(*void* *device, *int* speed)

Sets a new CAN bitrate.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | device       | pointer to TXT object. |
| in      | speed        | new CAN bitrate (in Hz)|

### *int* ftop_get_finfo(*void* *device, *ft_faults* *finfo)

Returns TXT's current fault information. See ... for more information on ft_faults (via out parameter).

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to TXT object  |
| *out*   | **finfo**    | pointer to ft_faults struct |

Return:  
        Status code (always 0)

### *int* ftop_get_values(*void* *device, *int* values[*FT_MAX_INPUTS + FT_MAX_COUNTERS*])

Returns an array with the current values (state for switch and digital, distance for ultrasonic,
raw voltage for resistor/thermistor) for the all inputs and the current counts for all counters
(via out parameter).

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to TXT object. |
| *out*   | **finfo**    | pointer to int array with FT_MAX_INPUTS + FT_MAX_COUNTERS fields (12)|

Return:  
        Status code (always 0)


### *void* ftop_power_down(*void* *device)

Powers down TXT.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to TXT object  |


### *void* ftop_reset(*void* *device)

As of now, this function does nothing.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to TXT object  |


### *void* ftop_set_terminator(*void* *device, *int* mode)

Toggels whether or not to use a termitator for FDCAN.  
mode = 0 disabels the terminator, mode = 1 enabels it.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to TXT object  |
| *in*    | **mode**     | new mode               |


### *void* ftop_set_uid(*void* *device, *uint32_t* uid)

Sets a new uid for the TXT.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to TXT object  |
| *in*    | **uid**      | new uid                |


### *void* ftop_update_config(*void* *device)

Updates the TXT's input/output configuration. This function must be called after allocating new sensors
and actuators for them to become usable. Since this functions requires communication with the M4, the
update is not in effect immedeatly after the function returns, so a sleep might be used to make sure the
peripheral is usuable. For updating the master TXT, 10 *ms* is sufficient, updating slave TXT takes up
to 70 *ms*.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to TXT object  |

### *int* ftop_wait_event(*void* *device, *uint32_t* emask)

Blocks the thread and waits for a TXT event to occur. (see ...)

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to TXT object  |
| *in*    | **emask**    | bitmask for the desired events |


## Universal Input & Counter functions

### *int* ftop_get_distance(*void* *device)

Returns the current distance from a ultrasonic distance sensor in *cm*.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to ultrasonic object  |

Return:  
        Distance in *cm*

### *int* ftop_get_resistance(*void* *device)

Calulates and returns the resistance for Resistor and Thermistor devices.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to resistor    |

Return:  
        Resistance in *Ω*

### *int* ftop_get_state(*void* *device)

Returns the 'state' for universal inputs and counters. For digital devices, the state is
returned, for analog devices, the analog value is returned and for counters, the count is
returned.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to device      |

Return:  
        State for digital devices, value for analog devices, count for counters.

### *int* ftop_get_temperature(*void* *device)

Calculates and returns the temperature for the fischertechnik 1,5 *kΩ* NTC using the beta-model.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to thermistor  |

Return:  
        Temperature in *K*

### *int* ftop_get_voltage(*void* *device)

Returns the voltage for voltmeter devices.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to voltmeter   |

Return:  
        Voltage in *mV*

### *void* ftop_zero(*void* *device)

Resets a counter. This function can be called directly on a counter object or on an encoder motor object,
in that case the counter associated with the encoder is resetted. *Note*: This function requires communication
with the M4, therefore the reset is not in affect immediatly after the function is returned but after a brief
delay.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to counter or encoder |


## Output & Servo functions

### *unsigned int* ftop_get_pwm(*void* *device);

Returns current PWM setting for outputs or servos.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to output or servo |

Return:  
        PWM value [0, 512]

### *void* ftop_set_brightness(*void* *device, *int* value)

Sets the PWM value (brightness) for outputs.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to output      |
| *in*    | **value**    | new PWM value [0, 512] |

### *void* ftop_set_pwm(*void* *device, *int* value)

Sets the PWM value for outputs or servos.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | Pointer to output or servo |
| *in*    | **value**    | new PWM value [0, 512] |


## Motor & Encoder functions

### *void* ftop_motor_coast(*void* *device, *int* mask)

Coasts motors to a stop. The motors are selected using the bit mask. *Note*: The motors are **NOT** stopped immediatly!
The M4 will stop them in its next update cycle.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to motor or encoder |
| *in*    | **mask**     | bit mask of selected motors|

### *int* ftop_motor_get_distance(*void* *device)

Gets the distance covered by the encoder motor.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to encoder     |

Return:  
        distance covered

### *bool* ftop_motor_isrunning(*void* *device)

Returns whether or not the motor is currently running. *Note*: This does **not** mean the current speed
is not 0 and the motor is powered, it checks if the last motor command sent to the motor has been
executed or not.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to encoder     |

Return:  
        motor's running state

### *void* ftop_motor_set_step_counter(*void* *device, *void* *counter)

Sets a new counter for an encoder motor.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to encoder     |
| *in*    | **counter**  | pointer to counter     |

### *void* ftop_motor_set_speed(*void* *device, *int* speed)

Sets a new speed for a motor. The speed is in the range [-512, 512]. It does **NOT** start the motor!

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to motor or encoder |
| *in*    | **speed**    | new speed [-512, 512]  |

### *void* ftop_motor_start_distance(*void* *device, *int* distance, *void* *device2)

Immediatly starts the encoder motor to run the given distance. If a second encoder has been passed
as argument, both motors run syncronized. Otherwise, *NULL* is passed as 3rd argument. Both motor
run at their own speed that was set prior to this function call.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to encoder     |
| *in*    | **distance** | distance in steps      |
| *in*    | **device2**  | pointer to 2nd encoder or *NULL*|

### *void* ftop_motor_start_speed(*void* *device, *int* speed)

Immediatly starts the motor at the given speed.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to motor or encoder |
| *in*    | **speed**    | new speed [-512, 512]  |

### *void* ftop_motor_start_sync_distance(*void* *device, *int* distance, *int* mask)

Immediatly starts all motors selected by the bit mask. They are syncronized to run the given distance,
but each motor runs at its own speed that was set using *ftop_motor_set_speed*.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to motor or encoder|
| *in*    | **distance** | distance in steps      |
| *in*    | **mask**     | bit mask of selected motors|

### *void* ftop_motor_stop(*void* *device)

Immediatly stops motor or encoder.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to encoder     |

### *void* ftop_motor_stop_sync(*void* *device, *int* mask)

Immediatly stop all motors and encoders specified by the bit mask.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to motor or encoder|
| *in*    | **mask**     | bit mask of selected motors|
