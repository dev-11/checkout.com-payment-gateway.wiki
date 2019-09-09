# Approach

In my solution the responsibility of the `PaymentGateway.Service` is to communicate with the client of the bank, save the `Payments` and communicate with the `PaymentGateway.WebApi`. The whole solution is a closed world, there is no validation inside the service, because when the `WebApi` calls the `Service` there should be no incorrect data. Every validation is happening at the entry point of system, in the `WebApi`

##### `IPaymentService` and its implementation

Responsibility: Control the flow inside the service to implement the solution itself.

##### `IRepository` and its implementation

Responsibility: Write and read from a repository, which is an `IDictionary<Guid, Payment>` in the implementation.

##### `IBankClient` and its mock implementation 

Responsibility: Provide a communication interface for the Bank, and make it interchangeable to a real implementation. 

##### `Payment`

Dom object to represent a processed payment

##### `PaymentRequest`

Dom object to represent a payment request

##### `PaymentResponse`

Dom object to represent a response of a request

