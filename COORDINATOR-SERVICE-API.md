## Coordinator service API

### Base URL: `/api`

### Endpoints

#### Get Plant Data by User

- **URL:** `/api/getPlantData/{user}`
- **Method:** `GET`
- **Headers:**
  - `authorization`: `string` (required)
- **Response:**
  ```json
  [
    {
      "id": "integer",
      "plantname": "string",
      "place": "string",
      "startTimeToHarvest": "date",
      "endTimeToHarvest": "date"
    }
  ]
  ```

#### Search for a Plant

- **URL:** `/api/searchPlant/{plant}`
- **Method:** `GET`
- **Headers:**
  - `authorization`: `string` (required)
- **Response:**
  ```json
  {
    "name": "string",
    "watering": "string",
    "sun_requirements": "string",
    "cycle": "string",
    "growing_degree_days": "integer",
    "sowing_method": "string",
    "harvest_time": "string",
    "image": "string"
  }
  ```

#### Add a Plant

- **URL:** `/api/addPlant`
- **Method:** `POST`
- **Headers:**
  - `authorization`: `string` (required)
- **Request Body:**
  ```json
  {
    "plantName": "string",
    "username": "string"
  }
  ```
- **Response:**
  ```json
  "Plant added successfully."
  ```

#### Modify a Plant

- **URL:** `/api/plant`
- **Method:** `PUT`
- **Headers:**
  - `authorization`: `string` (required)
- **Request Body:**
  ```json
  {
    "plantName": "string",
    "plantId": "integer"
  }
  ```
- **Response:**
  ```json
  {
    "id": "integer",
    "place": "string",
    "planted": "timestamp",
    "toHarvest": "timestamp"
  }
  ```

#### Delete a Plant

- **URL:** `/api/deletePlant/{plantId}`
- **Method:** `DELETE`
- **Headers:**
  - `authorization`: `string` (required)
- **Response:**
  ```json
  "Plant deleted successfully."
  ```

