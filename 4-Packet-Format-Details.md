

## Packet Formats
### Horus Binary v3 - 32 byte to 128 byte format
Horus Binary V3 extends on Horus Binary V2 by using ASN.1 for the packet format encoding along with adding additional 32,48,64,96 and 128 byte frames. Details on the ASN.1 specification can be found [here](https://github.com/projecthorus/horusdemodlib/blob/horusv3dev/horusbinaryv3/README.md). The unique word remains the same as Horus Binary V1 and V2 however the CRC checksum moves to the start and is what is used to determine if the packet is V1/V2 or V3

|Byte No. |Data Type|Size (bytes)|Description|
|---|---|---|---|
|0 | uint16 | 2 | CRC16-CCITT Checksum |
|... | ... | ... | ASN.1 Data |


### Horus Binary v2 - 32 byte format
The 32-byte v2 format is the previous Horus Binary telemetry format. It is based on the 22-byte format of Horus v1, but with an expanded payload ID field to allow for more unique callsigns, and additional space is available for custom data. It has now been replaced with Horus v3 , which no longer needs payload IDs, and is much more customizable.

|Byte No. |Data Type|Size (bytes)|Description|
|---|---|---|---|
|0| uint16 |2| Payload ID (0-65535) |
|2| uint16 | 2 | Sequence Number |
|4| uint8 | 1 | Time-of-day (Hours) | 
|5| uint8 | 1 | Time-of-day (Minutes) | 
|6| uint8 | 1 | Time-of-day (Seconds) |
|7| float | 4 | Latitude |
|11| float | 4 | Longitude |
|15 | uint16 | 2 | Altitude (m) |
|17 | uint8 | 1 | Speed (kph) |
|18 | uint8 | 1 | Satellites | 
|19 | int8 | 1 | Temperature (deg C) |
|20 | uint8 | 1 | Battery Voltage |
|21 | ??? | 9 | Custom data |
|30 | uint16 | 2 | CRC16-CCITT Checksum |

The custom data fields must be described in [this json file](https://github.com/projecthorus/horusdemodlib/blob/master/custom_field_list.json) which will need a new entry added for each new callsign.

### Horus Binary v1 (22 bytes)
**Note: This packet format has now been retired, and the Horus v2 format is now in use.**

|Byte No. |Data Type|Size (bytes)|Description|
|---|---|---|---|
|0| uint8 |1| Payload ID (0-255) |
|1| uint16 | 2 | Sequence Number |
|3| uint8 | 1 | Time-of-day (Hours) | 
|4| uint8 | 1 | Time-of-day (Minutes) | 
|5| uint8 | 1 | Time-of-day (Seconds) |
|6| float | 4 | Latitude |
|10| float | 4 | Longitude |
|14 | uint16 | 2 | Altitude (m) |
|16 | uint8 | 1 | Speed (kph) |
|17 | uint8 | 1 | Satellites | 
|18 | int8 | 1 | Temperature (deg C) |
|19 | uint8 | 1 | Battery Voltage |
|20 | uint16 | 2 | CRC16-CCITT Checksum |

## Payload IDs
Horus Binary v1 and v2 use a numerical payload ID instead of a textual callsign. These payload IDs are decoded to a textual callsign during the decoding process through the [payload ID list](https://github.com/projecthorus/horusdemodlib/blob/master/payload_id_list.txt). Users can request their own payload ID by either [raising an issue](https://github.com/projecthorus/horusdemodlib/issues) on this repository, or raising a [pull request](https://github.com/projecthorus/horusdemodlib/pulls) with the required changes.
**Note: We no longer accept any requests for v1 IDs, and will likely be stopping accepting requests for v2 IDs in the near future.**

The v2 32-byte mode enables a large number of payload IDs, and so payloads using this mode will be allocated IDs > 256 to enable the 0-255 range priority for v1 and 16-byte v2 payloads.