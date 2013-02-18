Running the RSS Reader Recipes application is a 3 step process. Run each of these steps sequentially. Each of these components can either be deployed in multiple machines or in a single machine. **The default configurations make all these components run in a single machine.**

## Run Eureka Server

Please follow the instruction [here](https://github.com/Netflix/eureka/wiki/Building-Eureka-Client-and-Server) to first build Eureka. **Note:** Make sure your tomcat listens on port 80 (in server.xml) as Eureka server, by default, is configured to run on port 80. You will need to start tomcat as sudo for running on port 80. 

After a successful build, copy the WAR artifact to your tomcat deployment directory under _$TOMCAT_HOME/webapps/

<pre><code>
cp ./eureka-server/build/libs/eureka-server-XXX-SNAPSHOT.war $TOMCAT_HOME/webapps/eureka.war
</code></pre>

Start your tomcat server. At the end of this step, [http://localhost/eureka](http://localhost/eureka) should be up and showing the registered sample client. You might have to wait for a few minutes to get the eureka server running.

## Run Middle Tier Service

By now, you should have successfully [built](https://github.com/Netflix/recipes-rss/wiki/Building-RSS-Middle-Tier-and-Edge) the RSS Reader application. Set the APP environment:
<pre><code>
export APP_ENV=dev
</code></pre>

Run the following command from the home directory of the RSS Recipes app:
<pre><code>
java -jar rss-middletier/build/libs/rss-middletier-*SNAPSHOT.jar
</code></pre>

At the end of this step, [http://localhost/eureka](http://localhost/eureka) should be showing the registered Middle tier client as well. You might have to wait for a minute to get the Middle tier registered.

## Run Edge Service

Set the APP environment:
<pre><code>
export APP_ENV=dev
</code></pre>

Run the following command from the home directory of the RSS Recipes app:
<pre><code>
java -jar rss-edge/build/libs/rss-edge-*SNAPSHOT.jar
</code></pre>


You are all set to play with the [RSS Reader Page](http://localhost:9090/jsp/rss.jsp). Here are sample RSS feeds that you can add to the Reader:

* http://rss.msnbc.msn.com/id/3032091/device/rss/rss.xml
* http://feeds.washingtonpost.com/rss/politics
* http://news.yahoo.com/rss/us
* http://rss.cnn.com/rss/edition.rss
* http://feeds.feedburner.com/TechCrunch/
* http://rss.cnn.com/rss/money_autos.rss