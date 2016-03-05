### Overview

Gravity requires a number of subsystems to function. It uses JackRabbit, a Java Content Repository, to store data and configurations. Currently we connect to JackRabbit over RMI. We run JackRabbit on a Tomcat instance. In order to communicate between nodes of the Gravity cluster we use the HornetQ Java Message Queue. HornetQ runs in it's own JVM, and can also be clustered across multiple servers. The Gravity web application runs in a separate instance of Tomcat.

### MongoDB

Gravity uses Jackrabbit Oak which is included in the Gravity binary. Jackrabbit Oak connects to MongoDB from each Gravity node. The preferred environment for running MongoDB is Ubuntu 14.04. Follow the below instructions for setting up MongoDB on each server:

https://docs.mongodb.org/v3.0/tutorial/install-mongodb-on-ubuntu/

There are multiple ways to deploy MongoDB. You can run MongoDB stand alone, and in a development environment you can run MongoDB on the same machine as Gravity. There are two other deployment architectures for MongoDB; replica sets and shards. Replica sets replicates all the data to slaves. Typically there will be three servers, the primary and two secondary. Potentially you can query the replica sets to take load off the primary. If the primary fails a election is held to vote for one of the secondary servers to take over as primary, providing high availability.

https://docs.mongodb.org/manual/tutorial/deploy-replica-set/#verify-the-initial-replica-set-configuration

The other approach is Shards, where the data set is split up based on the values of certain fields. This approach appears to be somewhat more complex than replica sets, but provides a more scalable solution as every node is involved equally. 

http://www.javahotchocolate.com/notes/mongodb-sharding.html

https://docs.mongodb.org/manual/tutorial/deploy-shard-cluster/

### HornetQ

HornetQ JMS Server has several different configurations. The way we currently run it in production is as a single stand alone server. It is configured without any persistent storage with in memory messages only. Gravity does not depend on the persistence of queues, but performance is important, hence why we do not configure persistence. It is possible to cluster HornetQ servers, although we have found some issues trying to run it in a VM. We connect to HornetQ though RMI.

HornetQ is easily installed by downloading the binary from the web site 

http://hornetq.jboss.org/downloads

Usually this can be installed into the /opt directory of your server. You will need to configure the queues and topics that Gravity uses. These are defined in the hornetq-jms.xml file. Add the following XML configuration to this file.

`   <queue name="gravityEvents">`

      `<entry name="/queue/gravityEvents"/>`

   `</queue>`

   `<topic name="gravityCacheInvalidation">`

      `<entry name="/topic/gravityCacheInvalidation"/>`

   `</topic>`

   `<topic name="gravityCardLocking">`

      `<entry name="/topic/gravityCardLocking"/>`

   `</topic>`

   `<topic name="gravityPhaseChange">`

      `<entry name="/topic/gravityPhaseChange"/>`

   `</topic>`

   `<topic name="gravityIdGenerator">`

      `<entry name="/topic/gravityIdGenerator"/>`

   `</topic>`

### Gravity Web Application

Before deploying the Gravity Web Application into a tomcat instance you will need to copy a few jars into the /lib directory of Tomcat:
* hornetq-commons.jar
* hornetq-core-client.jar
* hornetq-jms-client.jar
* jboss-mc.jar
* jcr-2.0.jar

The HornetQ jars are not included in Gravity because the actual JMS system used can be swapped out. You could use ActiveMQ or any other JMS implementation. You should use the jars that come with the HornetQ installation. JCR-2 is required by JackRabbit. The jboss-mc jar is currently required to supply JMS classes.

Gravity requires two configuration files being placed in the /etc directory of your server, gravity.conf and hornetq.conf. The configuration points to the URL for the JackRabbit RMI URL exposed in tomcat and the HornetQ RMI port.

**/etc/gravity.conf**

`java.naming.factory.initial=org.jnp.interfaces.NamingContextFactory`

`java.naming.provider.url=jnp://127.0.0.1:2099`

`cache.clearschedule=0 0 0 * * *`

`automation.delay=60`

`repository.listener.enabled=true`

`repository.url=http://localhost:8090/jackrabbit-webapp-2.6.5/rmi`

`bulletin.username=boo`

`bulletin.password=boo`

`bulletin.url=bpp`

`bulletin.from=boo`

`bulletin.ratecode=boo`

**/etc/hornetq.conf**

`java.naming.factory.initial=org.jnp.interfaces.NamingContextFactory'

`java.naming.provider.url=jnp://localhost:2099'

'java.naming.factory.url.pkgs=org.jboss.naming:org.jnp.interfaces'


Once these jars and configuration files are in place the Gravity Web Application war file (see Build Instructions) can be dropped into the Tomcat webapp directory. 

When multiple Tomcat instances are configured to run Gravity they will communicate via HornetQ to determine a 'leader' which will handle special functions like generation of unique identifiers and running scheduled tasks. If the leader goes offline another server will be elected leader.

What this means is that if you have two or three Gravity web application servers you can stop and update one instance while the others take responsibility. A Gravity Cluster should therefore never require downtime.