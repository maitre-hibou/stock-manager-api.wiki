Some routes require a bearer token to be sent with each request. The token must be present in  the `Authorization` header like so :

```
Authorization: Bearer your-token-string
```

You can retrieve your token using the following `POST` request :

```
POST /auth/login
{
    "email": "test@example.com",
    "password": "password"
}
```

Administrator test user : 

`admin@stock-manager.local / password`


Normal test user : 

`user@stock-manager.local / password`

