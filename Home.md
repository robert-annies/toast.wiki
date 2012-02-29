## Introduction

Implementing REST services in Ruby on Rails usually means to follow the steps:

0. create a set of models which should be exposed resourcefully
1. for all models write a controller, maybe with help of plugins like _make_resourceful_, or craft by hand
  * put business logic, access control, paging into the controllers actions
  * remove and add actions according to the business logic
  * create the usual HTTP responses for the actions
2. set up routing for the controllers

One ends up with a lot of controllers that are similar, but not quite the same. They all mix the REST logic - which is a technical aspect - with business logic. To my experience controller code, which is quite neat at the start, gets overwhelmed by business logic and becomes hard to maintain, because it appears to be easy and quick to do that, instead of refactoring some model code. 

Toast is an experiment to separate the technical aspects of the controller (receive a request, decode it, do something with a model, create a response) from the business logic to that extent that coding a specialized controller becomes unnecessary. A widely recommended strategy is to code skinny controllers. For REST they become so skinny and similar that it makes sense to use a generic controller. Whatever there is different can be configured in the model class that is to be served by it. In other words: The model defines it's own controller. 

So where is MVC then? I think in modern web apps the VC part resides anyway in the client, leaving the back-end alone with the models and the business logic. In many JS frameworks even the models appear in the clients as Javascript objects as proxies using REST. What we actually need are models on the back-end side that speak REST. 

## User Manual

_The manual is a bit outdated and doesn't reflect the latest version, but version 0.3.2. There will be more configuration changes in the near future and this manual shall be updated then_

* [[installation]]
* [[configuration]]
* [[REST API]]

## Topics

* [[Outlook]]
* Security and access control
* REST and HATEOAS (Hypermedia as the Engine of Application State)
* Sessions
