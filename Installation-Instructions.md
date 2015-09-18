### Overview

Gravity requires a number of subsystems to function. It uses JackRabbit, a Java Content Repository, to store data and configurations. Currently we connect to JackRabbit over RMI. We run JackRabbit on a Tomcat instance. In order to communicate between nodes of the Gravity cluster we use the HornetQ Java Message Queue. HornetQ runs in it's own JVM, and can also be clustered across multiple servers. The Gravity web application runs in a separate instance of Tomcat.

### JackRabbit

JackRabbit 2.X is a complex system. It is possible to download the Web Application distribution as a war file and run it directly in Tomcat. This will establish a very simple file based repository. File based repositories are not recommended as they cannot be clustered easily. Current production implementations of JackRabbit use MySQL for the underlying storage which requires changes to the JackRabbit configuration. Using a database means you can have more than one JackRabbit instance. Even this approach results in a single point of failure at the database however.

JackRabbit Oak is a major rewrite of JackRabbit which utilizes MongoDB as a distributed NoSQL storage system rather than SQL databases like MySQL. When making the decision on the storage mechanism for Gravity we kept in mind that JackRabbit Oak would provide a true distributed storage system in the near future. JackRabbit Oak is now production ready according to the JackRabbit team, but we have not been able to verify it with Gravity at this point. In the near future we will attempt to certify JackRabbit Oak with Gravity.

### HornetQ

HornetQ JMS Server has several different configurations. The way we currently run it in production is as a single stand alone server. It is configured without any persistent storage with in memory messages only. Gravity does not depend on the persistence of queues, but performance is important, hence why we do not configure persistence. It is possible to cluster HornetQ servers, although we have found some issues trying to run it in a VM. We connect to HornetQ though RMI.

### Gravity Web Application

The Gravity Web Application war file can simply be dropped into a Tomcat webapp directory. It depends on two configuration files being placed in the /etc directory of your server, gravity.conf and hornetq.conf. The configuration points to the URL for the JackRabbit RMI URL exposed in tomcat and the HornetQ RMI port.

**/etc/gravity.conf**
    java.naming.factory.initial=org.jnp.interfaces.NamingContextFactory
    java.naming.provider.url=jnp://127.0.0.1:2099
    cache.clearschedule=0 0 0 * * *
    automation.delay=60
    repository.listener.enabled=true
    repository.url=http://localhost:8090/jackrabbit-webapp-2.6.5/rmi
    bulletin.username=boo
    bulletin.password=boo
    bulletin.url=bpp
    bulletin.from=boo
    bulletin.ratecode=boo

When multiple Tomcat instances are configured to run Gravity they will communicate via HornetQ to determine a 'leader' which will handle special functions like generation of unique identifiers and running scheduled tasks. If the leader goes offline another server will be elected leader.

What this means is that if you have two or three Gravity web application servers you can stop and update one instance while the others take responsibility. A Gravity Cluster should therefore never require downtime.