# Approach

In my solution the responsibility of the `PaymentGateway.WebApi` is to expose the `Service` to the outer world, validate the inbound request.

### Available endpoints

##### `HttpPost | /api/payment/processPayment`

Responsibility: Accept a `PaymentRequestDto` and if it is a valid request, send it to the `Service` to process it. Return the result of the request to the caller.

##### `HttpGet | /api/payment/getPayment`

Responsibility: Accept a valid `Guid` payment id and, ask the `Service` about the `Payment` of the `paymentId` and return it to the caller

### Namespaces and their responsibilities

##### `PaymentGateway.WebApi.Models` namespace.

Responsibility: Separate the entities of the `PaymentGateway.Service` namespace from the outer world.

##### `PaymentGateway.WebApi.Mappers` namespace.

Responsibility: Make conversation between the dtos and the own entities of the Payment Gateway

##### `PaymentGateway.WebApi.Validators` namespace.

Responsibility: Validate the incoming requests.

