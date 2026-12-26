# Resources

[ecplist.json](./ecplist.json) is a list of known ECP frames in a format suitable for use in other projects. Each entry has the following fields:

| Field          | Description                                                                         |
|----------------|-------------------------------------------------------------------------------------|
| `type`         | Frame type, such as `transit`, `access`, `vasonly` or `ignore`                      |
| `subtype`      | Optional. Narrows down the type, such as `home` or `pairing` for `access`           |
| `key`          | Optional. List of lowercase tags for searching, such as city, brand or system names |
| `value`        | Full ECP frame in hex, including the `6a` header, without CRC                       |
| `name`         | Human-readable name                                                                 |
| `description`  | Additional information, may be empty                                                |
| `selectable`   | Whether a device can be selected after receiving the frame                          |
| `applications` | Optional. List of applications that can be selected after receiving the frame       |

Each application has the following fields:

| Field           | Description                                                                        |
|-----------------|------------------------------------------------------------------------------------|
| `protocol`      | Protocol used by the application, such as `mifare_desfire`, `cna_calypso` or `emv` |
| `iso7816DfName` | DF name (ISO 7816 AID)                                                             |
| `iso7816FileId` | Optional. 2-byte ISO 7816 file identifier                                          |
| `desfireAid`    | Optional. 3-byte native DESFire AID, most significant byte first                   |

- Applications are only listed when known. Generic payment cards accepted by open-loop transit readers are left out;
- Reader group identifiers and BLE MAC addresses are filled with `deadbeef` as a placeholder;
- For transit, unknown payment network masks are set to zero;
- For car pairing, only the first TCI of each range is listed. For other values, refer to [configuration examples](../README.md#configuration-examples).

The `type`, `subtype`, `key` and `value` fields follow the format used by the Proxmark3 client.
