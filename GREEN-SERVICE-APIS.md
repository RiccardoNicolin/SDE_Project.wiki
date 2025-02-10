# Green Service API

### Base URL: `/plants`

### Endpoints

#### Get Plant Information

-   **URL:** `/plants`
-   **Method:** `GET`
-   **Query Parameters:**
    -   `name`: `string` (required) - The name of the plant to retrieve information for.
-   **Response:**
    
    ```json
    {
      "name": "string", (from perenual)
      "watering": "string", (from perenual)
      "sun_requirements": "string", (from openFarm)
      "cycle": "string", (from perenual)
      "growing_degree_days": "integer", (from openFarm)
      "sowing_method": "string", (from openFarm)
      "harvest_time": "string", (from perenual)
      "image": "string" (from perenual)
    }
    
    ```