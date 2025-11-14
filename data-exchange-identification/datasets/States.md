# States

## Description

Measurements from sensors that can be activated/deactivated. It can be plugs (with remote on/off capabilities).The tag that seperates them is the device_type which describes all the different devices.

## Data source

- **Type:** MQTT
- **Technology:** Mosquitto

## Data format

JSON

## Schema

N/A

## Field description

- `application_id`: project it refers to
- `site_id`: premises name (the name of the building block)
- `room_id`: specific room number
- `desk_no`: specific desk number (it refers to whether a sensor is placed on a desk or not | empty means no placement else is the desk_no)
- `zone_no`: zone of the room that the device is placed (the room is divided in virtual zones)
- `placement`: whether the sensor is placed indoors or outdoors
- `municipality`: the area that the sensor is located
- `device_id`: id that is unique for each sensor
- `device_type`: switch, AC, motion_sensor, etc
- `floor_id`: floor number
- `building_id`: in which building of the premises (site_id)
- `state`: numeric value that shows if a sensor was activated/deactivated, open/closed, motion/no_motion, on/off etc. (-1 express off/closed/no_motion etc and 1 express on/open/motion etc)
- `status`: the status of the sensor as a string value activated/deactivated, open/closed, motion/no_motion, on/off etc.
- `msg_timestamp`: the timestamp when the measurement was captured

## Sample

```json
{
  "site_id": "OTE-ACADEMY",
  "building_id": "COSMOTE LABS",
  "placement": "indoors",
  "municipality": "Marousi",
  "zone_no": "1",
  "room_id": "R105",
  "desk_no": "",
  "floor_id": "1",
  "device_id": "10502070602",
  "device_type": "smart_switch",
  "application_id": "AEROS",
  "state": 1,
  "status": "open",
  "msg_timestamp": "2024-10-31T11:19:58"
}
```
