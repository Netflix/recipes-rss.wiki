Running the RSS Reader Recipes application is a 3 step process. Run each of these steps sequentially. All of these components can either be deployed in multiple or in a single machine.

## * Run Eureka 

Please follow the instruction [here](https://github.com/Netflix/eureka/wiki/Building-Eureka-Client-and-Server) to first build and deploy Eureka.

At the end of this step, http://localhost/eureka should be up and showing the registered sample client.

## * Run Middle Tier Service

Run the following command from the home directory of the RSS Recipes app:
java -jar rss-middletier/build/libs/rss-middletier-*.jar

## * Run Edge Service

Run the following command from the home directory of the RSS Recipes app:
java -jar rss-edge/build/libs/rss-edge-0.1.0-SNAPSHOT.jar