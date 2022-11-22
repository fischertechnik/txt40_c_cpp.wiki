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

# C Slave Operations

The header ftslave.h defines functions for allocalting slave TXTs as well as functions
to query names, versions, serial numbers, firmware versions etc.

| Content                                        |
| ---------------------------------------------- |
| [ftop_get_slave_by_order](#get_slave_by_order) |
| [ftop_get_slave_by_uid](#get_slave_by_uid)     |
| [ftop_get_slave_by_name](#get_slave_by_name)   |
| [ftop_get_slave_by_SN](#get_slave_by_SN)       |
| [ftop_get_name](#get_name)                     |
| [ftop_get_version](#get_version)               |
| [ftop_get_firmware](#get_firmware)             |
| [ftop_get_slaves_number](#get_slaves_number)  |
| [ftop_get_txt_uid](#get_txt_uid)               |
| [ftop_get_txt_name](#get_txt_name)             |
| [ftop_get_txt_SN](#get_txt_SN)                 |
| [ftop_txt_mode](#txt_mode)                     |
| [ftop_txt_name](#txt_name)                     |

## Allocators

### <span class="type" id="get_slave_by_order">void *</span>ftop_get_slave_by_order(<span class="type">fttxt2 *</span>device, <span class="type">unsigned int</span> number)

Returns the slave TXT with the given number as network id. The network id is
the order in which the TXTs are connected to the CAN-network.
Returns *NULL* if *device* is **NOT** the master TXT or if a slave TXT with the
given network id does not exsist.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to master TXT  |
| *in*    | **number**   | network id             |


Return:  
        pointer to slave object

### <span class="type" id="get_slave_by_uid">void *</span>ftop_get_slave_by_uid(<span class="type">fttxt2 *</span>device, <span class="type">unsigned int</span> uid)

Returns the slave TXT with the given uid. Returns *NULL* if *device* is **NOT**
the master TXT or if a slave TXT with the given uid does not exsist.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to master TXT  |
| *in*    | **uid**      | uid                    |


Return:  
        pointer to slave object

### <span class="type" id="get_slave_by_name">void *</span>ftop_get_slave_by_name(<span class="type">fttxt2 *</span>device, <span class="type">const char *</span>name)

Returns the slave TXT with the given name. In order to get the slave based on
the extension number set in the TXT's menu, use this function with the name
'Extension.X' where X is the extension's number. Returns *NULL* if *device* is
**NOT** the master TXT or if a slave TXT with the given name does not
exsist.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to master TXT  |
| *in*    | **name**     | TXT name               |


Return:  
        pointer to slave object

### <span class="type" id="get_slave_by_SN">void *</span>ftop_get_slave_by_SN(<span class="type">fttxt2 *</span>device, <span class="type">const char *</span>sn)

Returns the slave TXT with the given serial number. Returns *NULL* if *device*
is **NOT** the master TXT or if a slave TXT with the given serial number does
not exsist.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to master TXT  |
| *in*    | **sn**       | serial number          |


Return:  
        pointer to slave object

## Utility Functions

### <span class="type" id="get_name">const char *</span> ftop_get_name(<span class="type">fttxt2 *</span>device)

Returns the TXT's name.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to TXT         |


Return:  
        TXT name

### <span class="type" id="get_version">int</span> ftop_get_version(<span class="type">fttxt2 *</span>device)

Returns the TXT's version.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to TXT         |


Return:  
        TXT version

### <span class="type" id="get_firmware">int</span> top_get_firmware(<span class="type">fttxt2 *</span>device)

Returns the TXT's firmware version.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to TXT         |


Return:  
        TXT firmware version

### <span class="type" id="get_slaves_number">unsigned int</span> ftop_get_slaves_number(<span class="type">fttxt2 *</span>device)

Returns the number of slave TXTs in the network.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to TXT         |


Return:  
        number of slaves

### <span class="type" id="get_txt_uid">uint32_t</span> ftop_get_txt_uid(<span class="type">fttxt2 *</span>device, <span class="type">unsigned int</span> number)

Returns the uid for the TXT with the given network id.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to master TXT  |
| *in*    | **number**   | network id             |

Return:  
        slave's uid

### <span class="type" id="get_txt_name">const char *</span>ftop_get_txt_name(<span class="type">fttxt2 *</span>device, <span class="type">unsigned int</span> number)

Returns the name for the TXT with the given network id.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to master TXT  |
| *in*    | **number**   | network id             |

Return:  
        slave's name

### <span class="type" id="get_txt_SN">const char *</span>ftop_get_txt_SN(<span class="type">fttxt2 *</span>device, <span class="type">unsigned int</span> number)

Returns the serial number for the TXT with the given network id.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to master TXT  |
| *in*    | **number**   | network id             |

Return:  
        slave's serial number

### <span class="type" id="txt_mode">void</span> ftop_txt_mode(<span class="type">fttxt2 *</span>device, <span class="type">int</span> mode)

Sets or changes the TXT's mode. Pass 0 for single mode, 1 for master mode and
2 for slave mode (see [ft_txt_mode](c_fttypes.md#fttxtmode) enum).

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to master TXT  |
| *in*    | **mode**     | new mode               |


### <span class="type" id="txt_name">void</span> ftop_txt_name(<span class="type">fttxt2 *</span>device, <span class="type">const char *</span>mode)

Sets new name for the TXT. A name is a 16 character string. The name can shorter.

| Type    | Paremeter    | Description            |
| ------- | ------------ | ---------------------- |
| *in*    | **device**   | pointer to master TXT  |
| *in*    | **name**     | new name               |