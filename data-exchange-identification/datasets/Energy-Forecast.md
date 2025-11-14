# Energy Forecast

## Description

Predicted energy consumption of a specific room, in specific time in the future, with specific occupancy of people.

## Data Source

- Type: MQTT
- Technology: Mosquitto

## Data Format

JSON

## Schema

N/A

## Field Description

- `room_id`: specific room number
- `room_volume`: The volume of a room. Measured in cubic meters. (we need and others ??)
- `datetime`: The exact date and time in which the measurements were captured
- `occupancy`: The number of people that are in a room. (we need and others ??)
- `enrg_cons_pred_xgb`: The predicted energy consumption.

## Sample

```json
{
    "room_id": "R105",
    "room_volume": 22.2,
    "datetime": "2023-09-25T07:35:00.126839437Z",
    "occupancy": 5,
    "enrg_cons_pred_xgb": 22.2
}
```
