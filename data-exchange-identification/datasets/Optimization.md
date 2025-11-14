# Optimization

## Description

Gives the optimum environmental values to minimize energy consumption in a specific time and room.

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
- `energy_gb`: The predicted energy consumption of a room. It is the outcome of a XGBoost model.
- `temp_pred_opt`: The calculated optimal temperature
- `humi_pred_opt`: The calculated optimal humidity
- `co02_pred_opt`: The calculated optimal co2
- `pm25_pred_opt`: The calculated optimal pm25
- `optim_energy_cons`: The calculated optimal energy consumption which can achieved

## Sample

```json
{
    "room_id": "R105",
    "room_volume": 22.2,
    "datetime": "2023-09-25T07:35:00.126839437Z",
    "occupancy": 5,
    "temp_pred_opt": 22.2,
    "humi_pred_opt": 22.2,
    "co02_pred_opt": 22.2,
    "pm25_pred_opt": 22.2,
    "optim_energy_cons": 22.2
}
```