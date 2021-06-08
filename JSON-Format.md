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

The `data` array attached to a health metric will typically contain a quantity value that corresponds to the associated `units` value along withe a timestamp:
```
...
"units",
"data": [
    {
        "qty": <Float>,
        "date": <Date (yyyy-MM-dd HH:mm:ss Z)>
    },
    ...
]
```


## Workouts