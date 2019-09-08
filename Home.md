# checkout.com payment gateway documentation

## The approach 

I solved this task as it a separate, closed service which has a single inbound interface, the WebApi and has communicates with one external service, the Acquiring Bank, via the IBankClient interface.

To make the life easier and not get lost in the details, the mock implementation of the IBankClient will successfully accept every request if the requested amount is between 0.01 and 100 units and will not if it's out of this range.

The solution can be broken down to two parts, the [PaymentGateway.WebApi](../PaymentGateway.WebApi) and the [PaymentGateway.Service](../PaymentGateway.Service)