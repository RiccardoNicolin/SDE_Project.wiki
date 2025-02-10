## User API

### Base URL: `/api/users`

### Endpoints

#### Add a User

-   **URL:** `/api/users`
-   **Method:** `POST`
-   **Request Body:**
    
    ```json
    {
      "username": "string",
      "password": "string",
      "email": "string"
    }
    
    ```
    
-   **Response:**
    
    ```json
    {
      "id": "integer",
      "username": "string",
      "email": "string"
    }
    
    ```
    

#### Get User by ID

-   **URL:** `/api/users/{id}`
-   **Method:** `GET`
-   **Response:**
    
    ```json
    {
      "id": "integer",
      "username": "string",
      "email": "string"
    }
    
    ```
    

#### Get User by Username

-   **URL:** `/api/users/username/{username}`
-   **Method:** `GET`
-   **Response:**
    
    ```json
    {
      "id": "integer",
      "username": "string",
      "email": "string"
    }
    
    ```
    
    -   Returns `404 Not Found` if the user does not exist.

#### User Login

-   **URL:** `/api/users/login`
-   **Method:** `POST`
-   **Request Body:**
    
    ```json
    {
      "username": "string",
      "password": "string"
    }
    
    ```
    
-   **Response:**
    
    ```json
    {
      "token": "string"
    }
    
    ```
    

#### Delete a User

-   **URL:** `/api/users/{id}`
-   **Method:** `DELETE`
-   **Response:**
    
    ```json
    "User deleted successfully."
    
    ```
    

----------

## Plant API

### Base URL: `/api/plants`

### Endpoints

#### Add a Plant

-   **URL:** `/api/plants/{userId}`
-   **Method:** `POST`
-   **Request Body:**
    
    ```json
    {
      "plantname": "string"
    }
    
    ```
    
-   **Response:**
    
    ```json
    {
      "id": "integer",
      "plantname": "string",
      "place": "string",
      "startTimeToHarvest": "date",
      "endTimeToHarvest": "date"
    }
    
    ```
    

#### Get Plants by User

-   **URL:** `/api/plants/user/{userId}`
-   **Method:** `GET`
-   **Response:**
    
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
    

#### Delete a Plant

-   **URL:** `/api/plants/{plantId}`
-   **Method:** `DELETE`
-   **Response:**
    
    ```json
    "Plant deleted successfully."
    
    ```
    

#### Get Last Plant ID

-   **URL:** `/api/plants/getId`
-   **Method:** `GET`
-   **Response:**
    
    ```json
    {
      "id": "integer"
    }
    
    ```
    

#### Update a Plant

-   **URL:** `/api/plants/{plantId}`
-   **Method:** `PUT`
-   **Request Body:**
    
    ```json
    {
      "id": "integer",
      "planted": "timestamp",
      "toHarvest": "timestamp",
      "place": "string"
    }
    
    ```
    
-   **Response:**
    
    ```json
    {
      "id": "integer",
      "plantname": "string",
      "place": "string",
      "startTimeToHarvest": "date",
      "endTimeToHarvest": "date"
    }
    
    ```