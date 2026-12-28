# Building a Level II Device

To build a VSCP Level II device you typically need a more capable microcontroller or a small embedded computer. A good choice of microcontroller is a 32-bit ARM Cortex-M series microcontroller with at least 64 kB of flash memory and 8 kB of RAM. If the device has a CAN interface it is a possible way to connect the device to the rest of the world. But the VSCP protocol is independent of the physical layer so you can use any other physical layer if you want.

You can also use a small embedded computer like a Raspberry Pi or an ESP32. These devices have more processing power and memory than a typical microcontroller and are easy to program using free tools.

To get started you can download the VSCP Level II firmware from [github](https://github.com/grodansparadis/vscp-firmware). The code is portable C, released under the MIT license, so you can use it in your own projects without any restrictions. The [vscp-firmware module reference](https://github.com/grodansparadis/vscp-firmware/blob/master/docs/README.md) describes every module in detail. Two complete Level II nodes to copy from are [vscp-demo-esp32-wifi-blinky](https://github.com/grodansparadis/vscp-demo-esp32-wifi-blinky) (ESP32: link protocol, UDP, multicast and MQTT) and [vscp-demo-link-stm32f401-wiz-ip20-blinky](https://github.com/grodansparadis/vscp-demo-link-stm32f401-wiz-ip20-blinky) (STM32F401 with a WIZ-IP20 Ethernet module).

## Step 1 - Add the firmware to your project

The files you need are in the **src** folder of the [vscp-firmware](https://github.com/grodansparadis/vscp-firmware) repository (it was called *common* before):

* [vscp-firmware-level2.h](https://github.com/grodansparadis/vscp-firmware/blob/master/src/vscp-firmware-level2.h) and [vscp-firmware-level2.c](https://github.com/grodansparadis/vscp-firmware/blob/master/src/vscp-firmware-level2.c) implement the protocol: register handling, the decision matrix, heartbeats and so on.
* [vscp-firmware-helper.c](https://github.com/grodansparadis/vscp-firmware/blob/master/src/vscp-firmware-helper.c) has the helper functions vscp-firmware-level2.c depends on (events, frames, JSON and GUIDs).
* [vscp-crc.c](https://github.com/grodansparadis/vscp-firmware/blob/master/src/vscp-crc.c) calculates frame CRCs.
* Add [vscp-link-protocol.c](https://github.com/grodansparadis/vscp-firmware/blob/master/src/vscp-link-protocol.c) if the node is a VSCP link protocol (TCP/IP) server, and [vscp-fifo.c](https://github.com/grodansparadis/vscp-firmware/blob/master/src/vscp-fifo.c) if you need event queues.

Add the **src** folder to the include path. The firmware also includes a file **vscp-projdefs.h** that you write for your project. It holds the compile time settings of your node.

With CMake the simplest way is to let CMake fetch the repository at a fixed commit when the project is configured:

```cmake
include(FetchContent)
FetchContent_Declare(
    vscp_firmware
    GIT_REPOSITORY https://github.com/grodansparadis/vscp-firmware.git
    GIT_TAG        <commit>
    SOURCE_SUBDIR  _no_cmake_   # Only the sources are used
)
FetchContent_MakeAvailable(vscp_firmware)
set(VSCP_FIRMWARE_DIR "${vscp_firmware_SOURCE_DIR}/src")

target_sources(${PROJECT_NAME} PRIVATE
    ${VSCP_FIRMWARE_DIR}/vscp-firmware-level2.c
    ${VSCP_FIRMWARE_DIR}/vscp-firmware-helper.c
    ${VSCP_FIRMWARE_DIR}/vscp-crc.c
)
target_include_directories(${PROJECT_NAME} PRIVATE ${VSCP_FIRMWARE_DIR})
```

You can also add the repository as a git submodule, for example in a folder called **third-party**, and add the files from *third-party/vscp-firmware/src* to your build.

## Step 2 - Set up the context

All state and configuration of the firmware is in a `vscp_frmw2_firmware_context_t` structure, defined in vscp-firmware-level2.h. A pointer to it, `pctx`, is the first argument of every function and every callback. (The old name `vscp_frmw2_firmware_config_t` still works.)

Clear the structure and set these members:

* **level** - Set this to **VSCP_LEVEL2** for a Level II device. With **VSCP_LEVEL1** the node uses a nickname and runs nickname discovery, as on a CAN4VSCP bus.
* **ops** - Pointer to your callbacks, see step 4. It must be set before `vscp_frmw2_init()` is called.
* **puserdata** - Free for your application, for example a pointer to its transport context. Set to NULL if you do not need it.
* **guid** - The GUID of the device.
* **index**, **zone**, **subzone** - Index, zone and subzone of your device. The decision matrix compares zone and subzone with the events it gets. They are typically registers of your device, so update the context when they are written.
* **interval_heartbeat** - Interval in milliseconds between heartbeat events, 0 to turn them off.
* **interval_caps** - Interval in milliseconds between capability events, 0 to turn them off.
* **userId**, **manufacturerId**, **manufacturerSubId**, **mdfurl**, **deviceName**, the firmware version fields, **standard_device_family** and **standard_device_type** - The values the firmware answers with for the standard registers. Restore the persistent ones (user id, nickname, ...) from your storage here.
* **pDm** - Pointer to the decision matrix storage, or NULL if you do not have a decision matrix.
* **nDmRows** - The number of rows in the decision matrix. 0 if you do not have one.
* **sizeDmRow** - The size of a row in the decision matrix.
* **regOffsetDm** - The first register of the decision matrix. Normally zero.
* **pageDm** - The register page of the decision matrix. Normally zero.
* **bDmLevel1Rows** - Set to use 8 byte Level I decision matrix rows also on a Level II device.
* **pInternalMdf** - Pointer to the MDF if your device stores it (NULL terminated), or NULL if the MDF is on a web server.
* **pEventsOfInterest** - Pointer to a list of events the device is interested in, ending with 0, or NULL. Set **bInterestedInAllEvents** if the device wants all events.

Other switches are **bEnableErrorReporting**, **bEnableLogging**, **bHighEndServerResponse** and **bEnableWriteProtectedLocations**. All of them are off by default.

## Step 3 - A millisecond clock

You need a millisecond clock source. It is used by the firmware for timing and timeouts. A microsecond clock is better still, as event timestamps are in microseconds.

## Step 4 - Implement the callbacks

The firmware talks to your hardware through a table of callbacks, a `vscp_frmw2_ops_t` structure. Fill it in and point **ops** in the context to it. Every callback gets `pctx` as its first argument. `vscp_frmw2_init()` returns **VSCP_ERROR_INIT_MISSING** if one of the mandatory callbacks is NULL.

Mandatory:

* **get_milliseconds** - Return the number of milliseconds since the system started.
* **get_timestamp** - Return a timestamp in microseconds. If you do not have a microsecond clock, return milliseconds * 1000.
* **send_event** - Send an event (a `vscp_event_t`, see [vscp.h](https://github.com/grodansparadis/vscp-firmware/blob/master/src/vscp.h)) over your communication interface. The event belongs to the firmware: copy it if you queue it, and do not free it.
* **set_event_time** - Set the time of an event. Set the fields to zero if the time is not known; the next VSCP interface the event passes then sets it.
* **read_reg** - Read one of your registers (page and a 32 bit register address) into `pval`.
* **write_reg** - Write one of your registers. The decision matrix registers are your registers too: map them, from **regOffsetDm**, to **pDm**.
* **stdreg_change** - A standard register that should be saved (user id, nickname, ...) was written. The new value is in the context: save it.

Optional, set to NULL if you do not need them:

* **restore_defaults** - Restore the device to its default configuration. Called when 0x55 and 0xAA are written to the restore register, and by a reset device event. If NULL, the register write answers **VSCP_ERROR_NOT_SUPPORTED** and a reset device event restarts the node without restoring defaults.
* **enter_bootloader** - Enter the bootloader. It must not return. Called by an enter bootloader event. If NULL, the event is answered with a NACK.
* **feed_watchdog** - Feed the watchdog during lengthy operations, such as the wait of a reset device event. If NULL, the watchdog is not fed.
* **dm_action** - A decision matrix row matched an event. The action and a pointer to its parameter are passed. If NULL, the decision matrix triggers no actions.

vscp-firmware before commit 3c5e5a5 (2026-12-28) called them without a check for NULL, so with older firmware set them even if they do nothing.

The current firmware does not call these, so they can be NULL:

* **reset** - Do a warm start of the device.
* **get_ip_addr** - Return the IPv4 (4 bytes) or IPv6 (16 bytes) address of the device.
* **segment_ctrl_heartbeat** - A segment controller heartbeat was received.
* **report_events_of_interest** - Report the events the device is interested in.

Each callback is described in [Level II callbacks](level2_callbacks.md).

## Step 5 - Start the firmware

Make your transport able to send, then call `vscp_frmw2_init(&ctx)`. It returns **VSCP_ERROR_SUCCESS** when everything is OK. Call `crcInit()` (vscp-crc.h) once at startup too: without it, frame CRCs are 0 and received CRCs are not checked.

## Step 6 - The main loop

Call `vscp_frmw2_work(&ctx, pev)` for every event your node receives, and periodically with `pev` set to NULL so the firmware can send heartbeats and handle its timers. Call it as often as possible. An event you pass to it still belongs to you afterwards, so free it.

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

vscp_frmw2_firmware_context_t ctx;
memset(&ctx, 0, sizeof(ctx));
ctx.level = VSCP_LEVEL2;
ctx.ops   = &my_ops;

crcInit();
if (VSCP_ERROR_SUCCESS == vscp_frmw2_init(&ctx)) {
  for (;;) {
    vscp_event_t *pev = my_receive_event();   // NULL if none
    vscp_frmw2_work(&ctx, pev);
    if (NULL != pev) {
      vscp_fwhlp_deleteEvent(&pev);
    }
  }
}
```

To send an event of your own, let `vscp_frmw2_setup_event()` fill in the header, the GUID of the node and the time, and allocate the data:

```c
vscp_event_t ev;
memset(&ev, 0, sizeof(ev));
if (VSCP_ERROR_SUCCESS == vscp_frmw2_setup_event(&ctx, &ev, 3)) {
  ev.vscp_class = VSCP_CLASS1_INFORMATION;
  ev.vscp_type  = VSCP_TYPE_INFORMATION_ON;
  ev.pdata[0]   = 0;            // index
  ev.pdata[1]   = ctx.zone;
  ev.pdata[2]   = ctx.subzone;
  ctx.ops->send_event(&ctx, &ev);
  free(ev.pdata);
}
```

That's it, now you have a basic VSCP Level II device. You can now start adding functionality to your device by implementing the decision matrix and handling events. Use [VSCP Works](https://github.com/grodansparadis/vscp-works-qt) to debug and work with your new device.

[filename](./bottom_copyright.md ':include')