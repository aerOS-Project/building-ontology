# Employee Desk Preferences

## Description

Employees' preferable desks to work inside the building.

## Data source

- **Type:** Relational database
- **Technology:** MySQL

## Data format

N/A

## Schema

```sql
CREATE TABLE EMPLOYEES_PREFERENCES (
    Id VARCHAR(45) NOT NULL PRIMARY KEY,
    DeskPref_A VARCHAR (45) NULL,
    DeskPref_B VARCHAR (45) NULL,
    DeskPref_C VARCHAR (45) NULL,
	Presence BOOLEAN NOT NULL,
	Rec_System_Rating SMALLINT CHECK(Rec_System_Rating BETWEEN 0 AND 10)
);
```

## Field description

- `Id`: The unique "Id" of each employee in the company. (the Id is used in order to avoid GDPR issues). The exact format of the "Id" is not decided yet, but it would be of CHAR Data Type.
- `DeskPref_A`: The unique "Desk Id" in which the specific employee prefers to work on. [1st (A), 2nd (B), 3rd (C) choice]
- `DeskPref_B`: The unique "Desk Id" in which the specific employee prefers to work on. [1st (A), 2nd (B), 3rd (C) choice]
- `DeskPref_C`: The unique "Desk Id" in which the specific employee prefers to work on. [1st (A), 2nd (B), 3rd (C) choice]
- Presence: Employee's presence in the building.
- Rec_System_Rating: Employee's rating for the recommendation system.

## Sample

| Id       | DeskPref_A | DeskPref_B | DeskPref_C | Presence | Rec_System_Rating |
|----------|------------|------------|------------|----------|-------------------|
| A1020001 | R105_01    | R108_07    | R204_02    | TRUE     | 5                 |
| A1020002 | R105_6     | R303_12    | R105_01    | FALSE    | 9                 |
| B2030001 | R204_02    | R512_05    | R303_12    | FALSE    | 2                 |
