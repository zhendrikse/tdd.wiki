# Communication with the outside world

## Introduction

A question that is often raised is: how do I keep practicing TDD when I
have to deal with the dependencies of my system to the outside world?
Examples of such 
dependencies are databases, file systems, networks, etc.
So isn't it inevitable then that my tests (gradually) become slow?


Since some of the coding katas in this repository specifically address 
this topic, this page explains the required concepts that are common
to all these katas. These concepts all fall under the umbrella of what's
generally known as the 
[Hexagonal Architecture](http://alistair.cockburn.us/Hexagonal+architecture) 
(a.k.a. Ports and Adapters).



 

https://github.com/zhendrikse/tdd/raw/master/assets/hex-arch.png

https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html

