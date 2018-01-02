# 01 Introduction

## What is Hibernate?

### Definition

Hibernate is a Java **open-source ORM framework** released in 2001 by Gavin King [1].
ORM: Object Relation Mapping means to map in-memory Java objects to  Database table entities (Relation model).[2]
Hibernate also provide a mechanism to query data.

### Advantages
- Improve productivity: use configuration metadata and common persistence tasks handled by the framework, instead of boil-plate code needed in JDBC-based application
- Increase maintainability: written few line of code are easy to maintain in the future
- Database Vendor independency: the same code  can connect to multiple supported Relation Database
- ORM implementation independency: using JPA API can isolate ORM implementation used (Hibernate, Toplink)
- Application server independency: Hibernate can work without an application server, and can integrate smoothly with application server services like: connection pool 
or transaction management provider
- Optimized performance: Hibernate offers many techniques to improve performance such as caching and lazy initialization

### Disdvantages
- Greater learning curve: basic Hibernate can be easily learned, however to take full advantage of Hibernate advanced topics
need to learned including a new query language, complex configuration, caching mechanism ...



+ [1]: Hibernate Wikipedia <https://en.wikipedia.org/wiki/Hibernate_(framework)>
+ [2]: Object Relational Impedance Mismatch Wikipedia <https://en.wikipedia.org/wiki/Object-relational_impedance_mismatch>
+ [3]: Hibernate Recipes: A Problem-Solution Approach, Gary Mak and Srinivas Guruzu

