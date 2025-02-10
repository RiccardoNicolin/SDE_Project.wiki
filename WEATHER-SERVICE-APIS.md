# Weather service API

### Base URL: `/weather`

### Endpoints

#### Get Weather Information

- **URL:** `/weather`
- **Method:** `GET`
- **Query Parameters:**
  - `location`: `string` (optional) - The geographical coordinates (latitude, longitude) of the location for which weather data is requested. Defaults to `"46.0400, 11.0759"` if not provided.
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
  ```

