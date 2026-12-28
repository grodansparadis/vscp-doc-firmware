# VSCP firmware helper

The file vscp-firmware-helper ([vscp-firmware-helper.h](https://github.com/grodansparadis/vscp-firmware/blob/master/src/vscp-firmware-helper.h), [vscp-firmware-helper.c](https://github.com/grodansparadis/vscp-firmware/blob/master/src/vscp-firmware-helper.c)) contains a subset of the helper functions that is available in the [VSCP helper library](https://grodansparadis.github.io/vscp-helper-lib/#/). The subset is carefully selected to keep resource usage as low as possible. The Level II firmware depends on it.

It has functions to

* make, copy and delete events (`vscp_fwhlp_newEvent()`, `vscp_fwhlp_mkEventCopy()`, `vscp_fwhlp_deleteEvent()`),
* convert events to and from frames (also encrypted) and strings, to and from JSON when `VSCP_FWHLP_JSON_SUPPORT` is defined (it needs cJSON), and to and from XML when `VSCP_FWHLP_XML_SUPPORT` is defined,
* parse and write GUIDs,
* parse numbers and measurement values.

All functions are described in the [vscp-firmware-helper](https://github.com/grodansparadis/vscp-firmware/blob/master/docs/vscp-firmware-helper.md) reference.

[filename](./bottom_copyright.md ':include')
