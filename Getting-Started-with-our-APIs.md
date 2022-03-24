# API Authentication
To access the Transact Payments Gateway APIs, the client needs to be authenticated.

To authenticate, the client application must send a  [JSON Web Token (JWT)](https://jwt.io)  in the authorization header of the HTTP request to our API.

To obtain this JWT, you send a `POST` request with your username and password to the endpoint `/api/auth/bearer-token`. We will authenticate your credentials and if successful, we will return to you the token and the expiration.

The example below shows how you the details of how to obtain the token on our sandbox environment. You can test this on  [Postman](https://www.postman.com) or your  favorite API testing tool.

**HTTP Method:** `POST`

**URL:** `https://sandbox.transact.co.ke/api/auth/bearer-token`

**HEADERS:**
`Content-Type: 'application/json'` 
`Accept: 'application/json'`

**BODY:**
```
{
    "email": "jon.snow@got.com",
    "password": "Gh0$t"
}
```

**200 OK RESPONSE**
```
{
    "statusCode": 200,
    "statusMessage": "Token generated successfully.",
    "payload": {
        "token": "eyJhbGciOiJSUzI1NiIsImtpZCI6ImIwNmExMTkxNThlOGIyODIxNzE0MThhNjdkZWE4Mzc0MGI1ZWU3N2UiLC...",
        "expiresIn": 3600
    }
}
```

## Tips about API Authentication
Once you receive the token, you need to always pass it  in the `Authorization` header as a `Bearer` token for every request to our API.

The token expires 1 hour (3600 seconds) after generation. You need to request new tokens after expiry.
