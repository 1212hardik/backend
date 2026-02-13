# API Endpoints and JSON Formats

This document lists all the main API endpoints in the project along with example JSON request/response formats for each.

---

## Women Category

- **Base URL:** `/api/women`

### Endpoints:

- `GET /api/women`  
  Get all Women categories  
  **Response:**  
  ```json
  [
    {
      "id": 1,
      "name": "Women Category Name",
      "subcategories": [
        {
          "id": 1,
          "name": "Subcategory Name"
        }
      ]
    }
  ]
  ```

- `GET /api/women/{id}`  
  Get Women category by ID  
  **Response:**  
  ```json
  {
    "id": 1,
    "name": "Women Category Name",
    "subcategories": [
      {
        "id": 1,
        "name": "Subcategory Name"
      }
    ]
  }
  ```

- `POST /api/women`  
  Create a new Women product  
  **Request:**  
  ```json
  {
    "name": "Product Name",
    "description": "Product Description",
    "price": 29.99,
    "stock": 100,
    "category": "Women",
    "sub_category": "Dresses",
    "img": "image_url"
  }
  ```  
  **Response:** Created Women product JSON

- `PUT /api/women/{id}`  
  Update Women category by ID  
  **Request:**  
  ```json
  {
    "name": "Updated Women Category",
    "subcategories": []
  }
  ```  
  **Response:** Updated Women category JSON

- `DELETE /api/women/{id}`  
  Delete Women category by ID  
  **Response:** No content (204)

---

## Women Subcategory

- **Base URL:** `/api/women-subcategories`

### Endpoints:

- `GET /api/women-subcategories`  
- `GET /api/women-subcategories/{id}`  
- `POST /api/women-subcategories`  
- `PUT /api/women-subcategories/{id}`  
- `DELETE /api/women-subcategories/{id}`  

**JSON format similar to WomenSubcategory entity:**

```json
{
  "id": 1,
  "name": "Subcategory Name",
  "women": {
    "id": 1,
    "name": "Women Category Name"
  }
}
```

---

## Men Category

- **Base URL:** `/api/men`

### Endpoints:

- `GET /api/men`  
  Get all Men products  
  **Response:** Array of Men product JSON

- `GET /api/men/{id}`  
  Get Men product by ID  
  **Response:** Men product JSON

- `POST /api/men`  
  Create a new Men product  
  **Request:**  
  ```json
  {
    "name": "Product Name",
    "description": "Product Description",
    "price": 39.99,
    "stock": 50,
    "category": "Men",
    "sub_category": "Shirts",
    "img": "image_url"
  }
  ```  
  **Response:** Created Men product JSON

- `PUT /api/men/{id}`  
  Update Men product by ID  
  **Request:** Men product JSON  
  **Response:** Updated Men product JSON

- `DELETE /api/men/{id}`  
  Delete Men product by ID  
  **Response:** No content (204)

---

## Men Subcategory

- **Base URL:** `/api/men-subcategories`

### Endpoints:

- `GET /api/men-subcategories`  
- `GET /api/men-subcategories/{id}`  
- `POST /api/men-subcategories`  
- `PUT /api/men-subcategories/{id}`  
- `DELETE /api/men-subcategories/{id}`  

**JSON format similar to WomenSubcategory entity but for Men:**

```json
{
  "id": 1,
  "name": "Subcategory Name",
  "men": {
    "id": 1,
    "name": "Men Category Name"
  }
}
```

---

## Kids Category

- **Base URL:** `/api/kids`

### Endpoints:

- `GET /api/kids`  
  Get all Kids products  
  **Response:** Array of Kids product JSON

- `GET /api/kids/{id}`  
  Get Kids product by ID  
  **Response:** Kids product JSON

- `POST /api/kids`  
  Create a new Kids product  
  **Request:**  
  ```json
  {
    "name": "Product Name",
    "description": "Product Description",
    "price": 19.99,
    "stock": 75,
    "category": "Kids",
    "sub_category": "Toys",
    "img": "image_url"
  }
  ```  
  **Response:** Created Kids product JSON

- `PUT /api/kids/{id}`  
  Update Kids product by ID  
  **Request:** Kids product JSON  
  **Response:** Updated Kids product JSON

- `DELETE /api/kids/{id}`  
  Delete Kids product by ID  
  **Response:** No content (204)

---

## Kids Subcategory

- **Base URL:** `/api/kids-subcategories`

### Endpoints:

- `GET /api/kids-subcategories`  
- `GET /api/kids-subcategories/{id}`  
- `POST /api/kids-subcategories`  
- `PUT /api/kids-subcategories/{id}`  
- `DELETE /api/kids-subcategories/{id}`  

**JSON format similar to WomenSubcategory entity but for Kids:**

```json
{
  "id": 1,
  "name": "Subcategory Name",
  "kids": {
    "id": 1,
    "name": "Kids Category Name"
  }
}
```

---

# Notes

- All POST and PUT requests expect JSON bodies with the fields shown.
- Relationships are represented by nested objects with at least the `id` and `name` fields.
- Authentication headers (Basic Auth or JWT) must be included as per your security configuration.

This should help you test all APIs using Postman or any other REST client.
