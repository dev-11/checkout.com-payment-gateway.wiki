# checkout.com payment gateway

## The approach 

I solved this task as it a separate, closed service which has a single inbound interface, the WebApi and has communicates with one external service, the Acquiring Bank, via the IBankClient interface.

To make the life easier and not get lost in the details, the mock implementation of the IBankClient will successfully accept every request if the requested amount is between 0.01 and 100 units and will not if it's out of this range.

The solution can be broken down into two parts, the [PaymentGateway.WebApi](PaymentGateway.WebApi) and the [PaymentGateway.Service](PaymentGateway.Service)

I've tried to keep the solution as simple as possible and use SRP. 

## Extra mile bonus points

* [ ] Application logging

* [x] Application metrics

Default application metrics are available at the `/metrics` url in json, in the `/metrics-text` in text, and the `/env` will show the environment information.

* [ ] Containerization

* [ ] Authentication

* [x] API client

As this is a "POC", I used swagger to make the browser based api calls convenient 

* [x] Build script / CI

The GitHub repo is plugged in into Appveyor to build the solution, into CodeCov to see the code coverage, and into SonarCloud for quality gate purposes.  
  
[![Build status](https://ci.appveyor.com/api/projects/status/0c48aa6eqmtx51ny?svg=true)](https://ci.appveyor.com/project/dev-11/checkout-com-payment-gateway) 
[![codecov](https://codecov.io/gh/dev-11/checkout.com-payment-gateway/branch/master/graph/badge.svg)](https://codecov.io/gh/dev-11/checkout.com-payment-gateway) 
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=checkout.com-payment-gateway&metric=alert_status)](https://sonarcloud.io/dashboard?id=checkout.com-payment-gateway)

* [ ] Performance testing

* [ ] Encryption

* [ ] Data storage

* [x] Anything else you feel may benefit your solution from a technical perspective.

There not a single word about unit tests in the challenge statement, so probably the unit tests may fit this section