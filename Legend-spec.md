In layer config you can include `layer_config`:

```(json)

// basic
{
  "type": "basic",
  "items": [{"name": "name", "value": "1", "color": "#ff0000"}],
  "unit": "m."
}

// line
{
  "type": "lines",
  "items": [{"name": "name", "value": "1", "color": "#ff0000", "lineType": "dash"}],
  "unit": "m."
}

// gradient
{
  "type": "gradient",
  "items": [{"name": "name", "value": "1", "color": "#ff0000", "lineType": "dash"}],
  "unit": "m."
}

// choropleth
{
  "type": "choropleth",
  "items": [{"name": "name", "value": "1", "color": "#ff0000"}],
  "unit": "m."
}
```