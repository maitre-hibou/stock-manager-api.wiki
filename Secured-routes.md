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

## Product stock movements list

Used to retrieve the list of stock movements related to a given product.

```
GET /api/product/{product_uuid}/stock_movements
```

### Response example
```json
{
    "data": [
        {
            "quantity": 10,
            "direction": "in",
            "created_at": "2024-05-26T20:31:47.000000Z"
        },
        { ... }
    ],
    "links": {
        "first": "http://stock-manager.local/api/product/9c235438-2527-4761-ac34-436aab113e0c/stock_movements?page=1",
        "last": "http://stock-manager.local/api/product/9c235438-2527-4761-ac34-436aab113e0c/stock_movements?page=3",
        "prev": null,
        "next": "http://stock-manager.local/api/product/9c235438-2527-4761-ac34-436aab113e0c/stock_movements?page=2"
    },
    "meta": {
        "current_page": 1,
        "from": 1,
        "last_page": 3,
        "links": [
            {
                "url": null,
                "label": "&laquo; Previous",
                "active": false
            },
            {
                "url": "http://stock-manager.local/api/product/9c235438-2527-4761-ac34-436aab113e0c/stock_movements?page=1",
                "label": "1",
                "active": true
            },
            {
                "url": "http://stock-manager.local/api/product/9c235438-2527-4761-ac34-436aab113e0c/stock_movements?page=2",
                "label": "2",
                "active": false
            },
            {
                "url": "http://stock-manager.local/api/product/9c235438-2527-4761-ac34-436aab113e0c/stock_movements?page=3",
                "label": "3",
                "active": false
            },
            {
                "url": "http://stock-manager.local/api/product/9c235438-2527-4761-ac34-436aab113e0c/stock_movements?page=2",
                "label": "Next &raquo;",
                "active": false
            }
        ],
        "path": "http://stock-manager.local/api/product/9c235438-2527-4761-ac34-436aab113e0c/stock_movements",
        "per_page": 10,
        "to": 10,
        "total": 30
    }
}
```

# Stock movements

Stock movement routes are restricted to administrators only.

## Stock movements list

Used to retrieve the list of stock movements

```
GET /api/stock_movements
```

### Response example
```json
{
    "data": [
        {
            "quantity": 10,
            "direction": "in",
            "created_at": "2024-05-26T20:31:47.000000Z"
        },
        { ... }
    ],
    "links": {
        "first": "http://stock-manager.local/api/stock_movements?page=1",
        "last": "http://stock-manager.local/api/stock_movements?page=3",
        "prev": null,
        "next": "http://stock-manager.local/api/stock_movements?page=2"
    },
    "meta": {
        "current_page": 1,
        "from": 1,
        "last_page": 3,
        "links": [
            {
                "url": null,
                "label": "&laquo; Previous",
                "active": false
            },
            {
                "url": "http://stock-manager.local/api/stock_movements?page=1",
                "label": "1",
                "active": true
            },
            {
                "url": "http://stock-manager.local/api/stock_movements?page=2",
                "label": "2",
                "active": false
            },
            {
                "url": "http://stock-manager.local/api/stock_movements?page=3",
                "label": "3",
                "active": false
            },
            {
                "url": "http://stock-manager.local/api/stock_movements?page=2",
                "label": "Next &raquo;",
                "active": false
            }
        ],
        "path": "http://stock-manager.local/api/stock_movements",
        "per_page": 10,
        "to": 10,
        "total": 30
    }
}
```

## Stock movement creation

Use this route to create a new stock movement.

```
POST /api/stock_movements
{
    "product_id": "product_uuid",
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