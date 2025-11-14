# Environmental Dust

## Description

Environmental measurements for various dust particles and gasses by a specific sensor type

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
- `CO2_ppm`: Co2 in ppm
- `PM1_ug_m3`: particulate matter- 1 microns measured in μg/m3
- `PM2_5_ug_m3`: particulate matter- 2.5 microns measured in μg/m3
- `PM10_ug_m3`: particulate matter- 10 microns measured in μg/m3
- `bme_temp`: temperature in Celsius
- `bme_humi`: humidity in %
- `bme_pressure`: pressure in HPa
- `msg_timestamp`: the timestamp when the measurement was captured

## Sample

```json
{
  "site_id": "OTE-ACADEMY",
  "building_id": "COSMOTE LABS",
  "placement": "indoors",
  "municipality": "Marousi",
  "zone_no": "1",
  "desk_no": "",
  "room_id": "R105",
  "floor_id": "1",
  "device_id": "SenseAir-CO2-12_12",
  "device_type": "environmental_dust",
  "application_id": "AEROS",
  "CO2_ppm": 9.490408,
  "PM1_ug_m3": 7.514563,
  "PM2_5_ug_m3": 2.693471,
  "PM10_ug_m3": 1.184728,
  "bme_temp": 20.990109,
  "bme_humi": 55.2,
  "bme_pressure": 53.6,
  "msg_timestamp": "2024-10-31T11:19:58"
}
```
