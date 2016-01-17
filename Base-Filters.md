Base filters allow the data behind a card to have a base/underlying filter regardless of any other filters applied. This can be useful for:

* When you have a dataset of properties and you want to create a VizWit page of just city-owned properties
* When you have a dataset with multiple years of salaries and you want to create a VizWit page of a single year

Valid types: `=` `<` `>` `<=` `>=` `!=` `in` `not in` `and` `or`

Examples:
```json
[{
  "field": "arrest",
  "expression": {
    "type": "=",
    "value": false
  }
}]
```

```json
[
  {
    "field": "owner_1",
    "expression": {
      "type": "in",
      "value": [
        "CITY OF PHILA",
        "CITY OF PHILADELPHIA",
        "PHILA HOUSING AUTHORITY",
        "REDEVELOPMENT AUTHORITY",
        "PHILADELPHIA HOUSING",
        "REDEVELOPMENT AUTHORITY O",
        "PHILADELPHIA HOUSING AUTH",
        "PHILADELPHIA REDEVELOPMEN",
        "PHILA REDEVELOPMENT AUTH"
      ]
    }
  }
]
```