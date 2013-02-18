## Choosing Cassandra or InMemory persistence ([middletier*.properties](https://github.com/Netflix/recipes-rss/blob/master/rss-middletier/src/main/resources/middletier.properties))

User subscriptions can either be persisted in Cassandra or InMemory HashMap. The default option is to persist in InMemory. Overwrite the following configuration to choose Cassandra as the persistent store. Also, update the Cassandra configurations, which are shown below to fit your needs. Rebuild the Middle Tier Service after this config change.

<pre><code>
rss.store=cassandra **(Default is rss.store=inmemory)**
</code></pre>

## Cassandra Configuration ([middletier*.properties](https://github.com/Netflix/recipes-rss/blob/master/rss-middletier/src/main/resources/middletier.properties))

Following are the default Cassandra configurations. Overwrite them as needed and rebuild the Middle Tier Service

<pre><code>
* cassandra.host=ec2-54-234-8-47.compute-1.amazonaws.com
* cassandra.port=7102
* cassandra.maxConnectionsPerHost=3
* cassandra.keyspace=RSS
* cassandra.columnfamily=Subscriptions
</code></pre>