##Prerequisites

* Git version 1.7.11.3 or higher
* Gradle 1.0-milestone-9 or higher

##Build Steps

* Install the latest [git](http://git-scm.com/book/en/Getting-Started-Installing-Git) and [gradle](http://gradle.org/installation) packages.

*  Get the RSS Recipes source from github
   <pre><code> 
    git init
    git remote add --track master origin git@github.com:Netflix/recipes-rss.git
    git pull
   </pre></code> 

* Now, build the RSS Middle tier and Edge by executing the following in the directory where you pulled your sources.

    <pre><code> 
    ./gradlew clean build
    </pre></code> 

* After a successful build, you can find the following executable jars
     * RSS Middle Tier (./rss-core/build/libs/rss-core-*.jar )
     * RSS Edge (./rss-edge/build/libs/rss-edge-*.jar )