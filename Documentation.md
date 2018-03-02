## Build
Project-HomeFlix uses maven to manage all dependencies and to build the Software. In order to build Project-HomeFlix
make sure you have installed [Maven](https://maven.apache.org/).

Clone Project-HomeFlix       
`git clone https://github.com/Seil0/Project-HomeFlix.git`

go to the root folder of Project-HomeFlix and execute the following command      
`mvn package`

The final package can be found in /target.


## Used libraries and apis
* JFoenix: https://github.com/jfoenixadmin/JFoenix
* minimal-json: https://github.com/ralfstx/minimal-json
* sqlite-jdbc: https://github.com/xerial/sqlite-jdbc
* apache commons io: https://commons.apache.org/proper/commons-io/
* Apache Log4j 2: https://logging.apache.org/log4j/2.x/
* OMDb API: https://www.omdbapi.com/

## Naming-schema
Project-HomeFlix versions are named after a special naming schema.
The first part of the code name is plasma/glowing/solidify/fossilized, the second part is a random word.
Plasma will always be the latest major version, glowing, solidify and fossilized are minor versions.
For example the "cow" series:
* plasma cow
  * glowing cow
    * solidify cow
      * fossilized cow

A new name is always used with a new version, but a new version doesn't always get a new code name.

Code Names:
* bucket (0.3.7 - 0.4.0)
* cow (0.5.0 - current)
* vampire (future)

#homeflixisbetterthannetflix