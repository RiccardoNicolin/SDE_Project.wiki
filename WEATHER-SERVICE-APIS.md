# Weather service API

### Base URL: `/weather`

### Endpoints

#### Get Weather Information

- **URL:** `/weather`
- **Method:** `GET`
- **Query Parameters:**
  - `location`: `string` (optional) - The geographical coordinates (latitude, longitude) of the location for which weather data is requested. Defaults to `"46.0400, 11.0759"` if not provided (Trento).
- **Response:**
  ```json
  {
    "date": {
      "date": "string",
      "max_temp": "float",
      "min_temp": "float",
      "precipitation": "integer",
      "icon": "string"
    }
  }

for the next 10 days (in totale the json have 10 object containign the forecast for 10 days)
  ```

