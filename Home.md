# checkout.com payment gateway

## The approach 

I solved this task as it is a separate, closed service which has a single inbound interface, the WebApi and it communicates with one external service, the Acquiring Bank, via the IBankClient interface.

To make the life easier and not get lost in the details, the mock implementation of the IBankClient will successfully accept every request if the requested amount is between 0.01 and 100 units and will not if it's out of this range.

The solution can be broken down into two parts, the [PaymentGateway.WebApi](PaymentGateway.WebApi) and the [PaymentGateway.Service](PaymentGateway.Service)

I've tried to keep the solution as simple as possible. The documentation is also minimal as I believe the code should be self explaining. Here I'm just trying to write down my approach, but the code will tell the story of the solution.

## Areas you feel could be improved

* Not every type of debit/credit card types are handled, just the most common one.
* There is no validation between the cvv and the card number.
* There is no validation for real currency codes, not existing currency codes will pass the validation.
* There are no test cases simulating errors, like unhandled exceptions or for timeout from the bank.

## Extra mile bonus points

* [ ] Application logging

Originally I wanted to use the [AOP logging](https://github.com/dev-11/aop_logging) approach, but had no time to figure out how to use it with DI containers without making the code less readable.

* [x] Application metrics

Default application metrics are available at the `/metrics` url in json, in the `/metrics-text` in text, and the `/env` will show the environment information.

* [ ] Containerization

* [X] Authentication

Bearer token based authentication added to solution and also to swagger UI

* [x] API client

As this is a "POC", I used swagger to make the browser based api calls convenient 

* [x] Build script / CI

The GitHub repo is plugged in into Appveyor to build the solution, into CodeCov to see the code coverage, and into SonarCloud for quality gate purposes (code coverage is disabled in SonarCloud due to instability).  
  
[![Build status](https://ci.appveyor.com/api/projects/status/0c48aa6eqmtx51ny?svg=true)](https://ci.appveyor.com/project/dev-11/checkout-com-payment-gateway) 
[![codecov](https://codecov.io/gh/dev-11/checkout.com-payment-gateway/branch/master/graph/badge.svg)](https://codecov.io/gh/dev-11/checkout.com-payment-gateway) 
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=checkout.com-payment-gateway&metric=alert_status)](https://sonarcloud.io/dashboard?id=checkout.com-payment-gateway) [![Codacy Badge](https://api.codacy.com/project/badge/Grade/3c55011ba340411ea507d0861f5f411e)](https://www.codacy.com/manual/dev-11/checkout.com-payment-gateway?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=dev-11/checkout.com-payment-gateway&amp;utm_campaign=Badge_Grade) [![Maintainability](https://api.codeclimate.com/v1/badges/ac6e1d72c31ad47232d4/maintainability)](https://codeclimate.com/github/dev-11/checkout.com-payment-gateway/maintainability)

* [ ] Performance testing

* [x] Encryption

https redirect is enabled on the solution even so, it would be nice to have encrypted payload instead of the raw json 

* [ ] Data storage

* [x] Anything else you feel may benefit your solution from a technical perspective.

There not a single word about unit tests in the challenge statement, so probably the unit tests may fit this section