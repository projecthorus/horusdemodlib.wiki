HorusBinary V3 uses ASN.1 to define the protocols specification. ASN.1 has some flexibility advantages over the previous struct process. It provides unaligned length values, optional fields and standardised decoding and encoding. The ASN.1 spec for horusbinaryv3 can be found in `horusbinaryv3/HorusBinaryV3.asn1`

We have a [playground](https://projecthorus.github.io/horusdemodlib/) to test encoding, decoding, visualising Horus Binary V3.

For full details see `horusbinaryv3/README.md` for more details.

tl;dr/Summary/Tips:
* You don't need to submit a PR to add callsign or packet format
* Text fields consume a lot of bytes, use sparingly. This isn't APRS, you don't need a comment field
* Payload sizes can be mix and matched. You may want to send a long packet occasionally, and shorter packet other times. A longer packet is harder to decode
* There are number of included sesors - temperature, humidity, volts, counts, pressure. Using these fields will save packet length
* You can have 4x extraSensors in a basic setup
  * Each one of these sensors can have either have 4x integers, 4x reals, 8x bits, or one string (length 255)
  * Sending a name is optional, if its received it will be cached. This allows scenarios of only sending names occasionally 
* You can have more than 4x by ensuring you send the name with the values all the time
* There is also a `customData` for data that doesn't otherwise fit. Horusdemodlib will not attempt to decode this
* Sensors will be sent to sondehub in the following format `(name or unknown)_(extraSensor index)_(index of value)`
* When encoding ensure that the encoded data fits into the packet size you are intending to use. You can choose to either use large packet sizes, or you may want to cycle through sensors or values

Example packet with logs of data:
```python
{ # This is an example packet that will be way too big, but it highlights all the features
            "payloadCallsign": "abcDEF-0123abc-",
            "sequenceNumber": 65535,
            "timeOfDaySeconds": 86400,
            "latitude": 9000000,
            "longitude": -18000000,
            "altitudeMeters": 50000,
            "velocityHorizontalKilometersPerHour": 255,
            "gnssSatellitesVisible": 31,
            "ascentRateCentimetersPerSecond": 32767,
            "pressurehPa-x10": 1270,
            "temperatureCelsius-x10": {
                "internal": -127,
                "external": 127,
                "custom1": -127,
                "custom2": 127,
                
            },
            "humidityPercentage":100,
            "milliVolts": {
                "battery": 0,
                "solar": 16383,
                "custom1": 0,
                "custom2": 16383,
                },
            "counts": [1,100,1000,10000,100000,1000000,1000000],
            "gnssPowerSaveState": "tracking",

            "extraSensors": [
                {
                    "name": "hbk8359hbk8359hbk835", 
                    "values": ("horusInt", [1,2]) 
                },
                {
                    "name": "crm114",
                    "values": ("horusBool", {
                        "b0": True,"b1": True,"b2": True,"b3": True,"b4": True,"b5": True,"b6": True,"b7": True
                    })
                },
                { 
                    "values": ("horusStr", "ABCEDFGEFGH123324asdbkjbsdg")
                },
                {
                    "values": ("horusReal",[0.1234,1232342345234234,0.1234,1232342345234234])
                }
            ],
        }
```
