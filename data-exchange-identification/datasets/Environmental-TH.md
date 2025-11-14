# Environmental TH

## Description

Environmental measurements: Temperature, Humidity taken from env sensors that are placed somewhere in the room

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
- `temperature`: temperature in Celsius
- `humidity`: humidity in %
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
  "device_id": "10504062801",
  "device_type": "environmental_nop",
  "application_id": "AEROS",
  "temperature": 25.2,
  "humidity": 53.6,
  "msg_timestamp": "2024-10-31T11:19:58"
}
```
