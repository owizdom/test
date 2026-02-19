# NYC Taxi Data Explorer — Backend API

Flask + SQLite API for the Urban Mobility dashboard.

## Base URL

```
http://localhost:8080
```

## Setup

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Run the ETL pipeline (generates processed/cleaned_trips.csv)
python pipeline.py

# 3. Load data into SQLite
python load_data_to_sql.py

# 4. Start the API
python app.py
```

---

## Endpoints

### GET /api/stats
Overall dataset statistics (total trips, averages, revenue).

```
http://localhost:8080/api/stats
```

---

### GET /api/trips
Paginated trip records with optional filters.

| Parameter    | Description                        |
|--------------|------------------------------------|
| page         | Page number (default: 1)           |
| per_page     | Rows per page (default: 50)        |
| borough      | Filter by pickup borough           |
| min_fare     | Minimum fare amount                |
| max_fare     | Maximum fare amount                |
| min_distance | Minimum trip distance              |
| max_distance | Maximum trip distance              |
| hour         | Filter by pickup hour (0–23)       |
| payment_type | Filter by payment type ID          |

```
http://localhost:8080/api/trips?borough=Manhattan&min_fare=5&max_fare=20
```

---

### GET /api/top-expensive
Returns the k most expensive trips using the **custom top-k algorithm** (no built-in sort).

| Parameter | Description                         |
|-----------|-------------------------------------|
| k         | Number of trips to return (default: 10) |

```
http://localhost:8080/api/top-expensive?k=5
```

Example response:
```json
[
  {"trip_id": 412, "fare_amount": 85.0, "trip_distance": 18.3},
  {"trip_id": 87,  "fare_amount": 72.5, "trip_distance": 14.1}
]
```

---

### GET /api/hourly
Trip counts and average fare grouped by hour of day.

```
http://localhost:8080/api/hourly
```

---

### GET /api/daily
Trip counts grouped by day of week.

```
http://localhost:8080/api/daily
```

---

### GET /api/boroughs
Trip stats (count, avg fare, avg distance, revenue) grouped by pickup borough.

```
http://localhost:8080/api/boroughs
```

---

### GET /api/top-zones
Top pickup and dropoff zones.

| Parameter | Description                    |
|-----------|--------------------------------|
| limit     | Number of zones (default: 15)  |

```
http://localhost:8080/api/top-zones?limit=10
```

---

### GET /api/fare-distribution
Fare amount distribution in $5 buckets ($0–$100).

```
http://localhost:8080/api/fare-distribution
```

---

### GET /api/zones/geojson
GeoJSON FeatureCollection of all taxi zone polygons (for the Leaflet map).

```
http://localhost:8080/api/zones/geojson
```

---

### GET /api/zone-heatmap
Pickup counts per zone for choropleth colouring.

```
http://localhost:8080/api/zone-heatmap
```

---

### GET /api/speed-analysis
Average speed by hour and borough (Manhattan, Brooklyn, Queens, Bronx).

```
http://localhost:8080/api/speed-analysis
```

---

### GET /api/payment-analysis
Trip count, avg fare, and avg tip broken down by payment type.

```
http://localhost:8080/api/payment-analysis
```

---

### GET /api/weekday-vs-weekend
Comparison of weekday vs weekend trip patterns.

```
http://localhost:8080/api/weekday-vs-weekend
```

---

### GET /api/search
Filter trips by zone name.

| Parameter | Description                          |
|-----------|--------------------------------------|
| zone      | Zone name substring to search        |
| sort_by   | Field to sort by (default: fare_amount) |
| limit     | Max results (default: 100)           |

```
http://localhost:8080/api/search?zone=Midtown&sort_by=trip_distance
```

---

## Notes

- Maximum 500 rows returned for `/api/trips`.
- `/api/top-expensive` fetches 1,000 rows from the DB and uses the custom algorithm to find the top k.
- All monetary values are in USD.
