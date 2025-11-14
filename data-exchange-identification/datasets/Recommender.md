# Recommender

## Description

Recommendation result, e.g., user with <employeeid> should pick one of the three desks in the given order

## Data source

- **Type:** MQTT
- **Technology:** Mosquitto

## Data format

JSON

## Schema

N/A

## Field description

- `employee_id`: employee that required recommendation
- `recommendations`: a dictionary that has the three recommended seats in order
- `desk_option_a`: the first desk recommendation
- `desk_option_b`: the second desk recommendation
- `desk_option_c`: the third desk recommendation

## Sample

```json
{
  "employee_id": "A1020001",
  "recommendations": {
      "desk_option_a": "R105_01",
      "desk_option_b": "R108_05",
      "desk_option_c": "R204_02"
  }
}
```