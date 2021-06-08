# JSON Format

JSON data exported will follow the format described below. All data will be encapsulated in a `data` object with `metrics` and `workouts` nodes containing health metrics and workouts respectively.

```
"data": {
    "metrics": <Array>,
    "workouts": <Array>
}
```

## Health Metrics

The `metrics` node contains an array of objects, each containing data for a particular health metric. Most health metrics data follows a common structure. Exceptions to this format are also documented below:

### Common Format

- `name`: `<String>`
- `units`: `<String>`
- `data`: `<Array>`

The `data` array attached to a health metric will contain a quantity value that corresponds to the associated `units` value, along with a timestamp:
```
...
"units",
"data": [
    {
        "qty": <Number>,
        "date": <Date (yyyy-MM-dd HH:mm:ss Z)>
    },
    ...
]
```

### Blood Pressure

```
...
"data": [
    {
        "date": <Date (yyyy-MM-dd HH:mm:ss Z)>,
        "systolic": <Number>,
        "diastolic": <Number>
    }
]
```

### Heart Rate

```
...
"data": [
    {
        "date": <Date (yyyy-MM-dd HH:mm:ss Z)>,
        "Min": <Number>,
        "Avg": <Number>,
        "Max": <Number>
    }
]
```

### Sleep Analysis

```
...
"data": [
    {
        "date": <Date (yyyy-MM-dd)>,
        "asleep": <Number>,
        "sleepStart": <Date (yyyy-MM-dd HH:mm:ss Z)>,
        "sleepEnd": <Date (yyyy-MM-dd HH:mm:ss Z)>,
        "sleepEnd": <Date (yyyy-MM-dd HH:mm:ss Z)>,
        "sleepSource": <String>,
        "inBed": <Number>,
        "inBedStart": <Date (yyyy-MM-dd HH:mm:ss Z)>,
        "inBedEnd": <Date (yyyy-MM-dd HH:mm:ss Z)> ,
        "inBedSource": <String>
    }
]
```

### Blood Glucose

```
...
"data": [
    {
        "date": <Date (yyyy-MM-dd HH:mm:ss Z)>,
        "qty": <Number>,
        "mealTime": <String> ("Before Meal" | "After Meal" | "Unspecified")
    }
]
```

### Heart Rate Notifications

### Sexual Activity

```
...
"data": [
    {
        "date": <Date (yyyy-MM-dd HH:mm:ss Z)>,
        "Unspecified":<Number>,
        "Protection Used":<Number>,
        "Protection Not Used":<Number>,
    }
]
```

### Handwashing

```
...
"data": [
    {
        "date": <Date (yyyy-MM-dd HH:mm:ss Z)>,
        "qty": <Number>,
        "value":<String> ("Complete" | "Incomplete")
    }
]
```

### Toothbrushing

```
...
"data": [
    {
        "date": <Date (yyyy-MM-dd HH:mm:ss Z)>,
        "qty": <Number>,
        "value":<String> ("Complete" | "Incomplete")
    }
]
```

## Workouts