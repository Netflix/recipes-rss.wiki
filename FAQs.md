## What should I do to deploy eureka in a different machine/port

* Update "eureka.port" to your desired port number, in eureka-server/conf/eureka-client.properties
* Update "eureka.serviceUrl.defaultZone" and "eureka.serviceUrl.default.defaultZone" to your desired machine name and/or port, in eureka-server/conf/eureka-client-test.properties
* Update "eureka.serviceUrl.default" to your desired machine name and/or port, in rss-middletier/src/main/resources/middletier.properties
* Update "eureka.serviceUrl.default" to your desired machine name and/or port, in rss-edge/src/main/resources/edge.properties

## What should I do to run middletier in a different machine

## What should I do to run edge in a different machine