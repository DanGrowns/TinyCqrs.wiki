# TinyCqrs
A small CQRS Library based on the [CQRS In Practice](https://www.pluralsight.com/courses/cqrs-in-practice) course by Vladimir Khorikov. Some of the code in this library was extended directly from Vladimir's examples in the course.

## The basics

CQRS stands for Command, Query Responsibility Segregation. The primary principle is to create a barrier between the commands in your system (writing) from queries (reading).

It is often described alongside [event sourcing](https://martinfowler.com/eaaDev/EventSourcing.html) but CQRS can still be used to reduce the complexity of CRUD apps and make it easier to aim towards the [single responsibility principle](https://en.wikipedia.org/wiki/Single-responsibility_principle).

> A sample application has been provided to explain some of these concepts, please note that it is a contrived example to explain overall concepts only.