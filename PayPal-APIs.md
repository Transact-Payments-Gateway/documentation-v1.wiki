## Authenticate
Use the [Authentication API](https://github.com/Transact-Payments-Gateway/documentation-v1/wiki/API-Authentication) to obtain the Bearer token you will use to make requests to the Paypal API

## Obtain the Paypal Access Token
To access the Paypal access token, make a `POST` request containing your `transactPaypalAppId` to `/api/paypal/access-token`. The transactPaypalAppId is found on your TransactGateway portal, once you have set up PayPal.

The example below shows how you the details of how to obtain the Paypal Access Token on our sandbox environment. You can test this on [Postman](https://www.postman.com/) or your favorite API testing tool.


**HTTP Method:** `POST`

**URL:** 

`https://sandbox.transact.co.ke/api/paypal/access-token`

**HEADERS:**

`Content-Type: 'application/json'` 

`Accept: 'application/json'`

`Authorization: 'Bearer YOUR_BEARER_TOKEN'`


**BODY:**

```
{
    "transactPaypalAppId": "525544-6433-4e9d-a449-d6d52099c36e"
}
```

**200 OK RESPONSE**
```
{
    "statusCode": 200,
    "statusMessage": "Payment successful.",
    "payload": "A21AAL32giXixUGM3rPMHiqViH2yLtabarVa_XMuu_LaAPXw0fhhQmDe7KocyBZDS4eadWeUj8jVaKqVJy6nomQaOzDO6TKMw"
}
```

You only need to get this PayPal Token Once - Our service will always ensure you have a fresh token going forward.
