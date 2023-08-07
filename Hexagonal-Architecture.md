# Communication with the outside world

## TDD and communication with external systems

A question that is often raised is: how do I practice TDD when I
have to deal with the dependencies of my system to the outside world?
Examples of such dependencies are databases, file systems, networks, etc.
So isn't it inevitable then that I eventually have to include 
tests involving these external systems in my tests and as 
a consequence my tests (gradually) become slow?

Many people are inclined to introduce mocks into their tests at
this point, but apparently these people haven't heard of the
[don't mock what you don't own](http://jmock.org/oopsla2004.pdf)
principle. A good but somewhat long read about this topic is also
Martin Fowler's well-known 
[mocks aren't stubs](https://martinfowler.com/articles/mocksArentStubs.html).

Since some of the coding katas in this repository specifically address 
this topic, this page discusses the required concepts that are common
to all these katas. These concepts all fall under the umbrella of what's
generally known as the 
[Hexagonal Architecture](http://alistair.cockburn.us/Hexagonal+architecture) 
(a.k.a. Ports and Adapters). Uncle Bob made this concept known as 
[clean architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html).

For the coding katas, the most important concepts to apply are dependency
inversion and (ports and) adapters. 

- [Dependency Inversion](https://stackify.com/dependency-inversion-principle/) 
  is the last of the five well-known
  [SOLID](http://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)
  principles. In a nutshell, it boils down to dictating to the outside world
  what the data should look like, as opposed to letting the outside world 
  determine your (object) model. The idea is to think in terms of the 
  domain model first and to make the 
  [primary and secondary actors](https://codesoapbox.dev/ports-adapters-aka-hexagonal-architecture-explained/)
  comply with the ubiquitous language established by our domain model. 
  This implies e.g. that no field names or data models from external systems
  should be able to "leak" into our domain model!
  
- [Ports and adapters](https://alistair.cockburn.us/hexagonal-architecture/):
  as is explained in
  [this article](https://codesoapbox.dev/ports-adapters-aka-hexagonal-architecture-explained/),
  "The main principle of the Ports &amp; Adapters architecture is to have 
  inputs and outputs on the edges of technology-agnostic code". 
  
![Hexagonal architecture](https://github.com/zhendrikse/tdd/raw/master/assets/hex-arch.png)

A good read is the 
[Ports and adapters as they should be](https://medium.com/wearewaes/ports-and-adapters-as-they-should-be-6aa5da8893b)
post by Felipe Flores.
By realizing the ports &amp; adapters by using
[the adapter pattern](https://refactoring.guru/design-patterns/adapter) 
(which is polymorphic by definition), we can keep our system under 
development testable all of the time.

![Hexagonal architecture](https://github.com/zhendrikse/tdd/raw/master/assets/hex-arch-unit.png)
