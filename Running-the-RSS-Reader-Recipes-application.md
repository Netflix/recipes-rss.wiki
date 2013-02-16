Running the RSS Reader Recipes application is a 3 step process. Run each of these steps sequentially. All of these components can either be deployed in multiple or in a single machine.

## Run Eureka 

Please follow the instruction [here](https://github.com/Netflix/eureka/wiki/Building-Eureka-Client-and-Server) to first build and deploy Eureka.

At the end of this step, [http://localhost/eureka](http://localhost/eureka) should be up and showing the registered sample client.

## Run Middle Tier Service

Set the APP environment:
<pre><code>
export APP_ENV=dev
</code></pre>

Run the following command from the home directory of the RSS Recipes app:
<pre><code>
java -jar rss-middletier/build/libs/rss-middletier-*.jar
</code></pre>

## Run Edge Service

Set the APP environment:
<pre><code>
export APP_ENV=dev
</code></pre>


Run the following command from the home directory of the RSS Recipes app:
<pre><code>
java -jar rss-edge/build/libs/rss-edge-0.1.0-SNAPSHOT.jar
</code></pre>