# 02 Architecture

![Hibernate Architecture](https://github.com/aloys/hibernate/blob/master/Hibernate_Archicture.jpg )

A Java application using Hibernate framework contains hibernate configuration (hibernate.cfg.xml / hibernate.properties) and also entity mappings as annotation or xml configuration.

This Java application interacts with Hibernate API by obtaining a **Session** object from **SessionFactory**, then directly invoking methods of the Session object or by creating **Query** object from Session and invokes its methods. Outside a container  (application server or framework like Spring), the Java Application manages Hibernate transcations on its own via the **Transaction** interface.