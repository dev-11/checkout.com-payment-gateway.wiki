# Approach

The responsibility of the `PaymentGateway.WebApi` is to expose the `Service` to the outer world, validate the inbound request. Every endpoint needs a valid Bearer token in the header to process the request. 

Nahida has the `curl` command to retrieve tokens for the API calls.

Sample call with Bearer token in header

```shell
curl -X POST "http://localhost:5000/api/payment/processPayment" \
  -H "accept: application/json" \
  -H "Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImtpZCI6Ik5qZzBOVUUxUmpCRE56QTFRMFpGTjBNMU9UVkNRemsyT0RWRE5VTTJPRGRGT0VVek56WTRRZyJ9.eyJpc3MiOiJodHRwczovL21hc3RlcmJyYW5jaC5hdXRoMC5jb20vIiwic3ViIjoieW9wSU9nQlNhMnZPZVJ2SzlRUnkxTG9Id09kMTFCbTVAY2xpZW50cyIsImF1ZCI6Imh0dHBzOi8vY2hlY2tvdXQuY29tLnBheW1lbnQtZ2F0ZXdheS5tYXN0ZXJicmFuY2guaW8vIiwiaWF0IjoxNTY4MDMyMTQ2LCJleHAiOjE1NjgxMTg1NDYsImF6cCI6InlvcElPZ0JTYTJ2T2VSdks5UVJ5MUxvSHdPZDExQm01IiwiZ3R5IjoiY2xpZW50LWNyZWRlbnRpYWxzIn0.3VMYPswKAdO2v4X8SgqdPihbtHOmLHt_Nx4B3Ul2osreQXhaa_XEQ5wDZ7qbGN_gScU1VU2_wqIP3Hy9DCLxeOGLfNQiETUv12xjMeocKCFuCnKmOMaiJ3jzLPyXUMn_GisP7qWETx7klQOYdSQoidEFsM7543CbeoTb4gxF6LNmomja3Oa9pjeuYVfbQQ1GbL2V7IvzqLTymV-cE9Q-WNQJOiCYvzxbgSWvlPzKEUYdi-vw548jtEHrk_Foj1wynkUfeh9-1BGsyMw6khQUlMLLF8EGk6Iu2GHKogjeUTt9WNAvM3PNWmrTfEFqqTwzrYf6-wRY1yAE8aQB5H517w" \
  -H "Content-Type: application/json-patch+json" \
  -d "{ \"card\": { \"cardNumber\": \"4500-4677-1782-4385\", \"expiryMonth\": 1, \"expiryYear\": 50, \"cvv\": 123 }, \"amount\": 1, \"currency\": \"GBP\"}"
```

### Available endpoints

##### `HttpPost | /api/payment/processPayment`

Responsibility: Accept a `PaymentRequestDto` and if it is a valid request, send it to the `Service` to process it. Return the result of the request to the caller.

Sample request
```json
{
  "card": {
    "cardNumber": "4500-4677-1782-4385",
    "expiryMonth": 1,
    "expiryYear": 50,
    "cvv": 123
  },
  "amount": 1,
  "currency": "GBP"
}
```

Sample response

```json
{
  "isRequestSucceeded": true,
  "paymentId": "43767651-6ddf-4414-bc3c-cd9fbb483f1a"
}
```

##### `HttpGet | /api/payment/getPayment`

Responsibility: Accept a valid `Guid` payment id and, ask the `Service` about the `Payment` of the `paymentId` and return it to the caller

Sample request
```
214e7bb5-deac-4b57-8991-a595ea6e3cf4
```

Sample response
```json
{
  "isSuccessful": true,
  "id": "214e7bb5-deac-4b57-8991-a595ea6e3cf4",
  "card": {
    "cardNumber": "4500-4677-1782-4385",
    "expiryMonth": 1,
    "expiryYear": 50,
    "cvv": 123
  },
  "amount": 1,
  "currency": "GBP"
}
```

### Namespaces and their responsibilities

##### `PaymentGateway.WebApi.Models` namespace.

Responsibility: Separates the entities of the `PaymentGateway.Service` namespace from the outer world.

##### `PaymentGateway.WebApi.Mappers` namespace.

Responsibility: Makes conversation between the dtos and the own entities of the Payment Gateway

##### `PaymentGateway.WebApi.Validators` namespace.

Responsibility: Validates the incoming requests.

