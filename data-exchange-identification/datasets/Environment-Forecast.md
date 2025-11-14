# Environment Forecast

## Description

Predicts temperature, humidity, co2, pm25 in a specific datetime in a specific room, for specific number of occupancy.

## Data Source

- Type: MQTT
- Technology: Mosquitto

## Data Format

JSON

## Schema

N/A

## Field Description

- `room_id`: specific room number
- `datetime`: The exact date and time in which the measurements were captured
- `room_volume`: The volume of a room. Measured in cubic meters. (we need and others ??)
- `state`: If a desk is occupied or not.
- `occupancy`: The number of people that are in a room. (we need and others ??)
- `temp_pred_xgb`: Predicted temperature of a room. It is the outcome of a XGBoost model.
- `humi_pred_xgb`: Predicted humidity of a room. It is the outcome of a XGBoost model.
- `co02_pred_xgb`: Predicted CO2 of a room. It is the outcome of a XGBoost model.
- `pm25_pred_xgb`: Predicted PM2.5 of a room. It is the outcome of a XGBoost model.

## Sample

```json
{
    "room_id": "R105",
    "room_volume": 22.2,
    "datetime": "2023-09-25T07:35:00.126839437Z",
    "state": 1,
    "occupancy": 5,
    "temp_pred_xgb": 22.2,
    "humi_pred_xgb": 22.2,
    "co02_pred_xgb": 22.2,
    "pm25_pred_xgb": 22.2
}
```
