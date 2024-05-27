All the routes present here require the use of a Bearer JWT token sent through the Authorization header.

# Product storage

Used to create a new product

```
POST /api/product
{
    "title": "A product title",
    "description": "The product description",
    "price": 20000,
    "vat": 20.0,
    "quantity": 20,
}
```

### Response example

```json
201 CREATED
{
    "id": "uuid_off_the_product"
}
```

# Product detail

Retrieve details of a given product.

```
GET /api/product/{product_id}
```

### Response example

```json
{
    "data": {
        "id": "9c235438-2527-4761-ac34-436aab113e0c",
        "title": "Small Thistle View",
        "description": null,
        "price": 940198,
        "vat": 10,
        "quantity": 0,
        "created_at": "2024-05-26T20:31:47.000000Z",
        "updated_at": "2024-05-26T20:31:47.000000Z",
        "owner": null
    }
}
```