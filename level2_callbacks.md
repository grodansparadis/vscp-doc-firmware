# Level II Callbacks

The Level II firmware talks to your hardware and application through a table of callbacks, a `vscp_frmw2_ops_t` structure defined in [vscp-firmware-level2.h](https://github.com/grodansparadis/vscp-firmware/blob/master/src/vscp-firmware-level2.h). Fill it in and set the **ops** member of the firmware context to point to it before you call `vscp_frmw2_init()`. The real functionality of your node is set by how you handle the callbacks. Here we go through each of them in turn.

```c
static const vscp_frmw2_ops_t my_ops = {
  .get_milliseconds = my_get_ms,
  .get_timestamp    = my_get_timestamp,
  .send_event       = my_send_event,
  .set_event_time   = my_set_event_time,
  .read_reg         = my_read_reg,
  .write_reg        = my_write_reg,
  .stdreg_change    = my_stdreg_change,
  .dm_action        = my_dm_action,
  .restore_defaults = my_restore_defaults,
  .enter_bootloader = my_enter_bootloader,
  .feed_watchdog    = my_feed_watchdog,
};

ctx.ops = &my_ops;
```

Every callback gets a pointer to the firmware context, `pctx`, as its first argument. Your own data can be reached through `pctx->puserdata`.

**get_milliseconds**, **get_timestamp**, **send_event**, **set_event_time**, **read_reg**, **write_reg** and **stdreg_change** are mandatory: `vscp_frmw2_init()` returns **VSCP_ERROR_INIT_MISSING** if one of them is NULL.

The other callbacks are optional: set the ones you do not need to NULL. What the firmware does instead is described for each callback below. vscp-firmware before commit 3c5e5a5 (2026-12-28) called **restore_defaults**, **enter_bootloader**, **feed_watchdog** and **dm_action** without a check for NULL, so with older firmware set those even if they do nothing.

The current firmware does not call **reset**, **get_ip_addr**, **segment_ctrl_heartbeat** and **report_events_of_interest**, so they can be NULL.

These callbacks replace the global `vscp_frmw2_callback_xxx()` functions of earlier versions of the firmware.

## Timing

### get_milliseconds

```c
uint32_t (*get_milliseconds)(vscp_frmw2_firmware_context_t *pctx);
```

Mandatory. Return the number of milliseconds since the system started. It is used for timing and timeouts.

#### Parameters

* **pctx** - Pointer to the firmware context. `pctx->puserdata` is free for your application.

#### Return value

Milliseconds since the system started.

### get_timestamp

```c
uint64_t (*get_timestamp)(vscp_frmw2_firmware_context_t *pctx);
```

Mandatory. Return a timestamp in microseconds. If you do not have a microsecond clock, return milliseconds * 1000. The resolution is lower but it works.

#### Parameters

* **pctx** - Pointer to the firmware context. `pctx->puserdata` is free for your application.

#### Return value

Timestamp in microseconds.

## Events

### send_event

```c
int (*send_event)(vscp_frmw2_firmware_context_t *pctx, vscp_event_t *pev);
```

Mandatory. Send an event over your communication interface. The event (`vscp_event_t`, see [vscp.h](https://github.com/grodansparadis/vscp-firmware/blob/master/src/vscp.h)) belongs to the firmware and is often on its stack. Copy it with `vscp_fwhlp_mkEventCopy()` if you queue it, and do not free it.

#### Parameters

* **pctx** - Pointer to the firmware context. `pctx->puserdata` is free for your application.
* **pev** - Pointer to the event to send.

#### Return value

**VSCP_ERROR_SUCCESS** on success, else an error code.

### set_event_time

```c
int (*set_event_time)(vscp_frmw2_firmware_context_t *pctx, vscp_event_t *pev);
```

Mandatory. Set the time of an event: date and time, and the timestamp in microseconds, or a Unix time in nanoseconds (`timestamp_ns`, frame version 1). Set the fields to zero if the time is not known. The next VSCP interface the event passes then sets the time.

#### Parameters

* **pctx** - Pointer to the firmware context. `pctx->puserdata` is free for your application.
* **pev** - Pointer to the event.

#### Return value

**VSCP_ERROR_SUCCESS** on success, else an error code.

### report_events_of_interest

```c
int (*report_events_of_interest)(vscp_frmw2_firmware_context_t *pctx);
```

Optional, not called by the current firmware. Report the events the device is interested in receiving.

#### Parameters

* **pctx** - Pointer to the firmware context. `pctx->puserdata` is free for your application.

#### Return value

**VSCP_ERROR_SUCCESS** on success, else an error code.

### segment_ctrl_heartbeat

```c
int (*segment_ctrl_heartbeat)(vscp_frmw2_firmware_context_t *pctx, uint16_t segcrc, uint32_t time);
```

Optional, not called by the current firmware. A segment controller heartbeat was received.

#### Parameters

* **pctx** - Pointer to the firmware context. `pctx->puserdata` is free for your application.
* **segcrc** - The segment CRC in the heartbeat.
* **time** - The time in the heartbeat.

#### Return value

**VSCP_ERROR_SUCCESS** on success, else an error code.

### get_ip_addr

```c
int (*get_ip_addr)(vscp_frmw2_firmware_context_t *pctx, uint8_t *ip, uint8_t size);
```

Optional, not called by the current firmware. Return the IP address of the device.

#### Parameters

* **pctx** - Pointer to the firmware context. `pctx->puserdata` is free for your application.
* **ip** - Buffer for the address.
* **size** - 4 for an IPv4 address, 16 for an IPv6 address.

#### Return value

**VSCP_ERROR_SUCCESS** on success, else an error code.

## Registers

### read_reg

```c
int (*read_reg)(vscp_frmw2_firmware_context_t *pctx, uint16_t page, uint32_t reg, uint8_t *pval);
```

Mandatory. Read one of your registers. User registers are below 0xffff0000; the firmware handles the standard registers itself. The decision matrix registers are user registers too: map them, from **regOffsetDm**, to **pDm**.

#### Parameters

* **pctx** - Pointer to the firmware context. `pctx->puserdata` is free for your application.
* **page** - Register page (normally 0 on a Level II device).
* **reg** - Register address.
* **pval** - Pointer to the byte that gets the value.

#### Return value

**VSCP_ERROR_SUCCESS** on success, else an error code. A register that can not be read is sent as zero.

### write_reg

```c
int (*write_reg)(vscp_frmw2_firmware_context_t *pctx, uint16_t page, uint32_t reg, uint8_t val);
```

Mandatory. Write one of your registers. If zone or subzone are registers on your device, update **zone** and **subzone** in the context too: the decision matrix uses them.

#### Parameters

* **pctx** - Pointer to the firmware context. `pctx->puserdata` is free for your application.
* **page** - Register page.
* **reg** - Register address.
* **val** - The value to write.

#### Return value

**VSCP_ERROR_SUCCESS** on success, else an error code.

### stdreg_change

```c
int (*stdreg_change)(vscp_frmw2_firmware_context_t *pctx, uint32_t stdreg);
```

Mandatory. A standard register that should be saved (user id, nickname, manufacturer id, GUID, ...) was written. The new value is in the context: save it to persistent storage. On a Level I node, save the nickname when this is called with **VSCP_STD_REGISTER_NICKNAME_ID_MSB**/**_LSB**, or the node runs nickname discovery at every start.

#### Parameters

* **pctx** - Pointer to the firmware context. `pctx->puserdata` is free for your application.
* **stdreg** - The standard register that changed.

#### Return value

**VSCP_ERROR_SUCCESS** on success, else an error code.

## Decision matrix

### dm_action

```c
int (*dm_action)(vscp_frmw2_firmware_context_t *pctx, const vscp_event_t *pev, uint8_t action, const uint8_t *pparam);
```

Optional: if NULL, the decision matrix triggers no actions. Called for every enabled decision matrix row that matches an event. Perform the action of the row.

#### Parameters

* **pctx** - Pointer to the firmware context. `pctx->puserdata` is free for your application.
* **pev** - The event that matched.
* **action** - The action of the row.
* **pparam** - Pointer to the action parameter in the row: one byte for a Level I row, the parameter area for a Level II row.

#### Return value

**VSCP_ERROR_SUCCESS** on success, **VSCP_ERROR_NOT_SUPPORTED** if the action is not supported, else an error code.

## System control

### restore_defaults

```c
int (*restore_defaults)(vscp_frmw2_firmware_context_t *pctx);
```

Optional: if NULL, the restore defaults register answers **VSCP_ERROR_NOT_SUPPORTED** and a reset device event restarts the node without restoring defaults. Restore the device to its default configuration: set all configuration values, and the persistent storage, to their defaults. Called when 0x55 and then 0xAA are written to the restore defaults register within one second, and by a reset device event (CLASS1.PROTOCOL).

#### Parameters

* **pctx** - Pointer to the firmware context. `pctx->puserdata` is free for your application.

#### Return value

**VSCP_ERROR_SUCCESS** on success, else an error code.

### enter_bootloader

```c
void (*enter_bootloader)(vscp_frmw2_firmware_context_t *pctx);
```

Optional: if NULL, the enter bootloader event is answered with a NACK. Called by an enter bootloader event (CLASS1.PROTOCOL). Put the device in bootloader mode. How this is done depends on your hardware and bootloader. This callback must not return.

#### Parameters

* **pctx** - Pointer to the firmware context. `pctx->puserdata` is free for your application.

### reset

```c
void (*reset)(vscp_frmw2_firmware_context_t *pctx);
```

Optional, not called by the current firmware. Reset the device (warm start).

#### Parameters

* **pctx** - Pointer to the firmware context. `pctx->puserdata` is free for your application.

### feed_watchdog

```c
void (*feed_watchdog)(vscp_frmw2_firmware_context_t *pctx);
```

Optional: if NULL, the watchdog is not fed. Feed the watchdog. Called during lengthy operations, such as the wait of a reset device event.

#### Parameters

* **pctx** - Pointer to the firmware context. `pctx->puserdata` is free for your application.

## Bootloader callbacks

These callbacks are only used if you have a VSCP bootloader in your application. If you do not have a bootloader you can ignore these callbacks.

### vscpboot_init_hardware

```cpp
  int vscpboot_init_hardware(void)
``` 
#### Return value
*  VSCP_ERROR_SUCCESS on success, else error code.

Initialize hardware. This should be the first method called.The communication interface should be opened here and the system should be ready to receive firmware code events when done.

### vscpboot_goApplication

```cpp
void
vscpboot_goApplication(void);
```

Jump to application code.

Typically this is code like

```cpp
  void (*foo)(void) = (void (*)())0x12345678;
  foo();
```

where 0x12345678 is the address to jump to.

### vscpboot_run

```cpp
  int vscpboot_run(void)
``` 

#### Return value
*  **VSCP_ERROR_SUCCESS** on success, else error code.

Check if the application has started.



### vscpboot_release_hardware

```cpp
  int vscpboot_release_hardware(void)
``` 
#### Return value
*  **VSCP_ERROR_SUCCESS** on success, else error code.

Free all used hardware resourcesand close communication interface.

### vscpboot_getBootFlag

```cpp
  uint8_t vscpboot_getBootFlag(void)
``` 
#### Return value
*  Bootflag for node. Zero return value means application should start. Nonzero return value means bootloader should start. Application can use other values for bootflag or multibyte storage as long as this routine report expected state.

Get Device bootflag from persistent storage.

### vscpboot_setBootFlag

```cpp
  int vscpboot_setBootFlag(uint8_t bootflag)
``` 
#### Parameters
*  **bootflag** New bootflag to set. Zero means application should start. Nonzero means bootloader should start.Application can use other values for bootflag or multi byte storage as long as this routine set proper state. 

#### Return value
*  **VSCP_ERROR_SUCCESS** on success, else error code.
  
Set Device bootflag in persistent storage. Application can use other values for bootflag or multibyte storage as long as this routine set proper state.

*  ### vscpboot_reboot

```cpp
  void vscpboot_reboot(void)
``` 
#### Return value
*  None.

Reboot the board. This method should never return.

### vscpboot_getConfig

```cpp
  vscpboot_config_t* vscpboot_getConfig(void)
```
#### Return value
*  Pointer to configuration structure.

Get pointer to configuration

### vscpboot_getGUID

```cpp
  uint8_t* vscpboot_getGUID(void)
```
#### Return value
*  Pointer to GUID.
  
Get GUID for device. On some devices GUID may be programmed by the firmware load process. This is typical for devices that have a id/userid in flash. For devices using Ethernet etc construct GUID in the usual manner. 

### vscpboot_isMemTypeValid

```cpp
  int vscpboot_isMemTypeValid(uint8_t type)
```
#### Parameters
*  **type** Memory type to check.
  
### Return value
*  Non zero if valid.
   
Check if memtype is valid. type == 0 is always valid

### vscpboot_isMemBankValid

```cpp
  int vscpboot_isMemBankValid(uint8_t bank)
```
#### Parameters
*  **bank** Memory bank to check.
  
### Return value
*  Non zero if valid.

Check if membank is valid. type == 0 is always valid

### vscpboot_programBlock

```cpp
  int vscpboot_programBlock(const uint8_t* pblock, uint8_t type, uint8_t bank)
```
#### Parameters
*  **pblock** Pointer to the block to program.
*  **type** Memory type.
*  **bank** Memory bank to program.
  
### Return value
*  **VSCP_ERROR_SUCCESS** on success and else error code.
  
Program a block

### vscpboot_calcPrgCrc

```cpp
  crc vscpboot_calcPrgCrc(void)
```
#### Return value
CRC-CCITT for programmed area. The CRC for the loaded data is calculated here. This is the CRC over all blocks programmed calculated with CRC-CCITT. For a successful programming this value should be the same as the one provided in the activate new image event.

### vscpboot_sendEventEx

```cpp
  int vscpboot_sendEventEx(vscpEventEx* pex)
```
#### Parameters
*  **pex** Pointer to VSCP event ex.
  
### Return value
*  **VSCP_ERROR_SUCCESS** on success.
  
  Send VSCP event ex

### vscpboot_getEventEx
```cpp
  int vscpboot_getEventEx(vscpEventEx* pex)
```
#### Parameters
*  **pex** Pointer to VSCP event ex structure.
  
### Return value
  * **VSCP_ERROR_SUCCESS** on success.
  
Should block until VSCP event is available.

**IMPORTANT!**
This routine should translate all VSCP_CLASS2_LEVEL1_PROTOCOL events to VSCP_CLASS1_PROTOCOL events.


[filename](./bottom_copyright.md ':include')