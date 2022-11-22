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

# C Allocators

The header ftalloc.h defines functions to allocate and free devices and a few
utility functions. The devices' main functionality is defined in the
[ftop.h](c_operations.md) header.

| Content                                                    |
| ---------------------------------------------------------- |
| [ftop_alloc_txt](#alloc_txt)                               |
| [ftop_alloc_switch](#alloc_switch)                         |
| [ftop_alloc_digital](#alloc_digital)                       |
| [ftop_alloc_voltmeter](#alloc_voltmeter)                   |
| [ftop_alloc_ultrasonic](#alloc_ultrasonic)                 |
| [ftop_alloc_resistor](#alloc_resistor)                     |
| [ftop_alloc_ncttermistor](#alloc_ncttermistor)             |
| [ftop_alloc_colorsensor](#alloc_colorsensor)               |
| [ftop_alloc_trail_follower](#alloc_trail_follower)         |
| [ftop_alloc_counter](#alloc_counter)                       |
| [ftop_alloc_lamp](#alloc_lamp)                             |
| [ftop_alloc_servo](#alloc_servo)                           |
| [ftop_alloc_motor](#alloc_motor)                           |
| [ftop_alloc_encoder](#alloc_encoder)                       |
| [ftop_alloc_motor_step_counter](#alloc_motor_step_counter) |
| [ftop_free_txt](#free_txt)                                 |
| [ftop_free_device](#free_device)                           |
| [ftop_alloc_mode](#alloc_mode)                             |
| [ftop_alloc_code](#alloc_code)                             |
| [ftop_check_usage](#check_usage)                           |
| [ftop_get_conn](#get_conn)                                 |
| [ftmop_get_typename](#get_typename)                        |
| [ftop_extend_range](#extend_range)                         |
| [ftop_get_txt](#get_txt)                                   |

## Allocators

*Note*: In case of an error, all allocator functions return *NULL*! It is
advisable to check the returned pointer before continuing.

```C
#include <ft/ft.h>

fttxt2 *txt = ftop_alloc_txt("auto", 65000);

if (txt == NULL) {
    // error during initialization of the TXT
    // handle error
    return 1;
}
```

### <span class="type" id="alloc_txt">fttxt2 *</span>ftop_alloc_txt(<span class="type">const char *</span>host, <span class="type">int</span> port)

Allocates the resourses for a [TXT 4.0](devices.md#txt) object and
initializes it. The object needs to be deleted using [ftop_free_txt](#free_txt) before the program
ends to free resourses! As of now, the parameteres for host and port are unused.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | host         | sting describing host, use *"auto"* (unused) |
| in      | port         | port (unused)          |

Return:  
        pointer to TXT object

### <span class="type" id="alloc_switch">ftdevice *</span>ftop_alloc_switch(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Allocates the resources for a [switch](devices.md#switch) device.

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection) enum
(*ftdev_i1 - ftdev_i8*) to specify the pin.  

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number [*ftdedv_i1 - ftdev_i8*] |

Return:  
        pointer to switch object

### <span class="type" id="alloc_digital">ftdevice *</span>ftop_alloc_digital(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Allocates the resources for a [digital](devices.md#digital) device.

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection) enum
(*ftdev_i1 - ftdev_i8*) to specify the pin.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number [*ftdedv_i1 - ftdev_i8*] |

Return:  
        pointer to digital object

### <span class="type" id="alloc_resistor">ftdevice *</span>ftop_alloc_resistor(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Allocates the resources for a [resistor](devices.md#resistor) device.

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection) enum
(*ftdev_i1 - ftdev_i8*) to specify the pin.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number [*ftdedv_i1 - ftdev_i8*] |

Return:  
        pointer to resistor object

### <span class="type" id="alloc_voltmeter">ftdevice *</span>ftop_alloc_voltmeter(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Allocates the resources for a [voltmeter](devices.md#voltmeter) device.

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection) enum
(*ftdev_i1 - ftdev_i8*) to specify the pin.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number [*ftdedv_i1 - ftdev_i8*] |

Return:  
        pointer to voltmeter object

### <span class="type" id="alloc_ultrasonic">ftdevice *</span>ftop_alloc_ultrasonic(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Allocates the resources for an [ultrasonic](devices.md#ultrasonic) device.

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection)
enum (*ftdev_i1 - ftdev_i8*) to specify the pin.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number [*ftdedv_i1 - ftdev_i8*] |

Return:  
        pointer to ultrasonic object

### <span class="type" id="alloc_ncttermistor">ftdevice *</span>ftop_alloc_ncttermistor(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Allocates the resources for a [ncttermistor](devices.md#ncttermistor) device.

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection) enum
(*ftdev_i1 - ftdev_i8*) to specify the pin.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number [*ftdedv_i1 - ftdev_i8*] |

Return:  
        pointer to ncttermistor object

### <span class="type" id="alloc_colorsensor">ftdevice *</span>ftop_alloc_colorsensor(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Allocates the resources for a [colorsensor](devices.md#colorsensor) device.

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection) enum
(*ftdev_i1 - ftdev_i8*) to specify the pin.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number [*ftdedv_i1 - ftdev_i8*] |

Return:  
        pointer to colorsensor object

### <span class="type" id="alloc_trail_follower">ftdevice *</span>ftop_alloc_trail_follower(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Allocates the resources for a [trail follower](devices.md#trailfollower) device.

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection) enum
(*ftdev_i1 - ftdev_i8*) to specify the pin.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number [*ftdedv_i1 - ftdev_i8*] |

Return:  
        pointer to trail follower object

### <span class="type" id="alloc_counter">ftdevice *</span>ftop_alloc_counter(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Allocates the resources for a [counter](devices.md#counter) device.

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection) enum
(*ftdev_c1 - ftdev_c4*) to specify the pin.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number [*ftdedv_c1 - ftdev_c4*] |

Return:  
        pointer to counter object

### <span class="type" id="alloc_lamp">ftdevice *</span>ftop_alloc_lamp(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Allocates the resources for a [lamp](devices.md#output-lamp) device.

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection) enum
(*ftdev_o1 - ftdev_o8*) to specify the pin.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number [*ftdedv_o1 - ftdev_o8*] |

Return:  
        pointer to lamp object

### <span class="type" id="alloc_servo">ftdevice *</span>ftop_alloc_servo(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Allocates the resources for a [servo](devices.md#servo) device.

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection) enum
(*ftdev_s1 - ftdev_s3*) to specify the pin.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number [*ftdedv_s1 - ftdev_s3*] |

Return:  
        pointer to servo object

### <span class="type" id="alloc_motor">ftdevice *</span>ftop_alloc_motor(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Allocates the resources for a [motor](devices.md#motor) device.

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection) enum
(*ftdev_m1 - ftdev_m4*) to specify the pin.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number [*ftdedv_m1 - ftdev_m4*] |

Return:  
        pointer to motor object

### <span class="type" id="alloc_encoder">ftdevice *</span>ftop_alloc_encoder(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Allocates the resources for an [encoder](devices.md#lamp) device including
the corresponding counter.

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection) enum
(*ftdev_m1 - ftdev_m4*) to specify the pin.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number [*ftdedv_m1 - ftdev_m4*] |

Return:  
        pointer to encoder object

### <span class="type" id="alloc_motor_step_counter">ftdevice *</span>ftop_alloc_motor_step_counter(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Allocates the resources for a counter associated with an encoder motor. This
function is mainly for internal purposes and usually not called by the user.

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection) enum
(*ftdev_c1 - ftdev_c4*) to specify the pin.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number [*ftdedv_c1 - ftdev_c4*] |

Return:  
        pointer to counter object

## Deallocators

### <span class="type" id="free_txt">void</span> ftop_free_txt(<span class="type">fttxt2 *</span>txt)

Deallocates the TXT object and frees all resources. This function **MUST** be
called before the program ends.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |

### <span class="type" id="free_device">void</span> ftop_free_device(<span class="type">ftdevice *</span>device)

Frees all resources and resets connection used by device.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | devicd       | pointer to device      |

## Utility Functions

### <span class="type" id="alloc_mode">int</span> ftop_alloc_mode(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Returns the mode of the device. For universal inputs, this function returns the
combination of [measurement mode and resolution](devices.md#inputs---generic)
and for outputs/motors the output configuration (whether it's an output or a motor).

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection) enum
(*ftdev_i1 - ftdev_i8*, *ftdev_o1 - ftdev_o8*, *ftdev_m1 - ftdev_m4*) to specify the
pin.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number             |

Return:  
        allocation mode

### <span class="type" id="alloc_code">int</span> ftop_alloc_code(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Returns the type of the device. For universal inputs, this function returns the
sensor type and for outputs/motors their type as well.

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection) enum
(*ftdev_i1 - ftdev_i8*, *ftdev_o1 - ftdev_o8*, *ftdev_m1 - ftdev_m4*) to specify the
pin.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number             |

Return:  
        allocation code (device type)

### <span class="type" id="check_usage">int</span> ftop_check_usage(<span class="type">fttxt2 *</span>txt, <span class="type">int</span> num)

Returns whether or not a device is allocated for that connector.

*Note*: Use the values from the [ftobjects_connection](c_fttypes.md#ftobjects_connection) enum
to specify the pin.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | txt          | pointer to TXT object  |
| in      | num          | pin number             |

Return:  
        pin usage

### <span class="type" id="get_conn">int</span> ftop_get_conn(<span class="type">ftdevice *</span>device)

Returns the connector number of given device.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | device       | pointer to device      |

Return:  
        pin number

### <span class="type" id="get_typename">const char *</span>ftmop_get_typename(<span class="type">unsigned int</span> t)

Returns the type name as a string. Takes the device type returned by
[ftop_alloc_code](#alloc_code) as input.

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | t            | device type            |

Return:  
        device name

### <span class="type" id="extend_range">void</span> ftop_extend_range(<span class="type">void *</span>device, <span class="type">int</span> mode)

Sets an input to normal or extended range. Pass 0 for normal detection range
(0 - 5 V) and 1 for extended range (0 - 9 V).  

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | device       | pointer to device      |
| in      | mode         | new mode: 0 (normal) - 1 (extended) |

### <span class="type" id="get_txt">void *</span>ftop_get_txt(<span class="type">void *</span>device)

Returns TXT object the device is connected.  

| Type    | Parameter    | Description            |
| ------- | ------------ | ---------------------- |
| in      | device       | pointer to device      |

Return:  
        pointer to TXT object
