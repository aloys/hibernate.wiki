# 02 Architecture

![Hibernate Architecture](https://github.com/aloys/hibernate/blob/master/images/Hibernate_Architecture.svg )

A **Java Application** using Hibernate framework contains **hibernate configuration** (hibernate.cfg.xml / hibernate.properties) and also **entity mappings** as annotation or xml configuration.This Java application interacts with Hibernate via **Hibernate API** or **JPA API**, both share the _same Hibernate implementation_. 

![Hibernate Implementation]( https://github.com/aloys/hibernate/blob/master/images/JPA_Hibernate.svg )
http://docs.jboss.org/hibernate/orm/5.1/userguide/html_single/images/architecture/JPA_Hibernate.svg


Using [JDBC](https://en.wikipedia.org/wiki/Java_Database_Connectivity) Hibernate can interact with supported relation **database**. In case this application is deployed in an Application Server or lightweight container like Spring, Hibernate can access transaction manager service via [JTA API](https://en.wikipedia.org/wiki/Java_Transaction_API) and perform components lookup (datasource, session factory, transaction manager ...)[JNDI API](https://en.wikipedia.org/wiki/Java_Naming_and_Directory_Interface).

## Hibernate API

| **Interface**        | **Description**           | 
| ------------- |:-------------:| 
|  **SessionFactory**  | https://docs.jboss.org/hibernate/orm/5.2/javadocs/org/hibernate/SessionFactory.html | 
|  **Session**   | https://docs.jboss.org/hibernate/orm/5.2/javadocs/org/hibernate/Session.html| 
|  **Transaction**  |https://docs.jboss.org/hibernate/orm/5.2/javadocs/org/hibernate/Transaction.html | 
|  **Query** | https://docs.jboss.org/hibernate/orm/5.2/javadocs/org/hibernate/Query.html | 

## JPA API

| **Interface**        | **Description**           | 
| ------------- |:-------------:| 
|  **EntityManagerFactory**  | https://docs.oracle.com/javaee/7/api/javax/persistence/EntityManagerFactory.html | 
|  **EntityManager**   | https://docs.oracle.com/javaee/7/api/javax/persistence/EntityManager.html | 
|  **EntityTransaction**  |https://docs.oracle.com/javaee/7/api/javax/persistence/EntityTransaction.html | 
|  **Query** | https://docs.oracle.com/javaee/7/api/javax/persistence/Query.html | 