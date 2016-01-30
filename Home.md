[![Build status](https://ci.appveyor.com/api/projects/status/guwi68ypx6i2bue8?svg=true)](https://ci.appveyor.com/project/dugooder/a-microservice)

###What is this?
[Microservices](http://martinfowler.com/articles/microservices.html#CharacteristicsOfAMicroserviceArchitecture), a focused service, is a popular design approach. I have created one microservice for my employer and using what I learned I making this template.  I believe this design pattern will be dominate for the foreseeable future for many use cases.

Microservices, like any design, have downsides like performance, complexity, implications to change over a system lifetime but with the emerging of cloud computing the benefits outweigh the short comings "right now."  Time will tell.  

Microservice articles:
* [Microservices - a definition of this new architectural term](http://martinfowler.com/articles/microservices.html#CharacteristicsOfAMicroserviceArchitecture)
* [Microservices: Decomposing Applications for Deployability and Scalability](http://www.infoq.com/articles/microservices-intro)
* [Pattern: Microservices Architecture](http://microservices.io/patterns/microservices.html)

####Design questions
* Is orchestration or choreography better in the enterprise? My current employer selected orchestration with gateways (only if needed).  We were told that that two microservices would never span a nature transaction boundary because of how we are designing the microservices (from the start of the project) and using a key/value or document-oriented database. Each collection would be defined to include any transactions boundaries.  
* Should a microservice be CRUD or [CQRS](http://martinfowler.com/bliki/CQRS.html)? CRUD was choose by my current employer. 

###How do I use it?
{To be written}