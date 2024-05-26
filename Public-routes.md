# API homepage

The homepage of the application API.

```
GET /api
```

### Response example

```json
{
    "version": "0.0.1",
    "status": "OK"
}
```

# Products list

The list of available products.

```
GET /api/product
```

### Response example

```json
{
    "data": [
        {
            "id": "9c235438-2527-4761-ac34-436aab113e0c",
            "title": "Small Thistle View",
            "description": null,
            "price": 940198,
            "vat": 10,
            "quantity": 0,
            "created_at": "2024-05-26T20:31:47.000000Z",
            "updated_at": "2024-05-26T20:31:47.000000Z",
            "owner": null
        },
        //...
    ],
    "links": {
        "first": "http://stock-manager.local/api/product?page=1",
        "last": "http://stock-manager.local/api/product?page=3",
        "prev": null,
        "next": "http://stock-manager.local/api/product?page=2"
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
                "url": "http://stock-manager.local/api/product?page=1",
                "label": "1",
                "active": true
            },
            {
                "url": "http://stock-manager.local/api/product?page=2",
                "label": "2",
                "active": false
            },
            {
                "url": "http://stock-manager.local/api/product?page=3",
                "label": "3",
                "active": false
            },
            {
                "url": "http://stock-manager.local/api/product?page=2",
                "label": "Next &raquo;",
                "active": false
            }
        ],
        "path": "http://stock-manager.local/api/product",
        "per_page": 10,
        "to": 10,
        "total": 30
    }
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