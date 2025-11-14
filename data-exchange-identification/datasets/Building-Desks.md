# Building Desks

## Description

A list with all the desks in the building flagged as free or reserved.

## Data source

- **Type:** Relational database
- **Technology:** MySQL

## Data format

N/A

## Schema

```sql
CREATE TABLE DESKS (
    Id VARCHAR(45) NOT NULL PRIMARY KEY,
    Is_Available BOOLEAN NOT NULL
);
```

## Field description

- `Id`: The unique "Id" of each desk in the building that the employees are allowed to choose from, in order to work there for the day. It is expressed as the combination of room_id and desk_no
- `Is_Available`: A "flag" that marks the specific desk as available/free (1) for use or unavailable/reserved (0).

## Sample

| Id      | Is_Available |
| ------- | ------------ |
| R105_01 | TRUE         |
| R105_02 | TRUE         |
| R105_06 | FALSE        |
| R106_01 | FALSE        |
| R108_07 | TRUE         |
| R204_02 | FALSE        |
| R209_01 | TRUE         |
| R303_12 | TRUE         |
| R512_05 | FALSE        |
