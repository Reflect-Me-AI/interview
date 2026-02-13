You are given a list of cities with coordinates:

```python
CITIES = [
  {"name": "Medellín", "lat": 6.2442, "lon": -75.5812},
  {"name": "Miami", "lat": 25.7617, "lon": -80.1918},
  {"name": "San Juan", "lat": 18.4655, "lon": -66.1057},
]
```

1. For each city, call Open-Meteo forecast endpoint:

* `https://api.open-meteo.com/v1/forecast` [link](https://api.open-meteo.com/v1/forecast)
* Request **daily**: `temperature_2m_max,temperature_2m_min`
* Use `forecast_days=1` (today only)

2. Build a summary list like:

```json
[
  {"city":"Medellín","max":..., "min":..., "avg": ...},
  ...
]
```

Where `avg = (max + min) / 2`.

3. Sort by `avg` descending.

4. POST the final payload to `https://httpbin.org/post` as JSON.

**Constraints / expectations**

* Python 3
* Use `requests` (or stdlib `urllib`, either is fine)
* Handle common failure modes: non-200, missing fields
* Keep it readable
