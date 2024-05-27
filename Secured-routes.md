All the routes present here require the use of a Bearer JWT token sent through the Authorization header.

# Product resource

## Product storage

Used to create a new product. Quantity specified here is used to create a new stock movement related to prodcut.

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

```
201 CREATED
{
    "id": "uuid_off_the_product"
}
```

## Product edition

Used to update a given product. Note here that you can't update quantity this way. To do so, you need to create a new stock movement.

```
PUT /api/product/{product_id}
{
    "title": "Small Thistle View",
    "description": null,
    "price": 940198,
    "vat": 10
}
```

### Response example

```
200 OK
{
    "id": "id_of_the_product"
}
```

## Product stock movement creation

Use this route to create a new stock movement related to given product.

```
POST /api/product/{product_id}/stock_movements
{
    "quantity": 10,
    "direction": "in"
}
```

### Response example

```
201 CREATED
{
    "id": "id_of_the_stock_movement"
}
```

# Stock movements
