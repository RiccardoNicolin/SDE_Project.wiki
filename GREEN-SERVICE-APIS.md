# Green Service API

## Base URL: `/plants`

### Endpoints

#### Get Plant Information

-   **URL:** `/plants`
-   **Method:** `GET`
-   **Query Parameters:**
    -   `name`: `string` (required) - The name of the plant to retrieve information for.
-   **Response:**
    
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