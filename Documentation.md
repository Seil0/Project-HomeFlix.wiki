## Build
Project-HomeFlix uses maven to manage all dependencies and to build the Software. In order to build Project-HomeFlix
make sure you have installed [Maven](https://maven.apache.org/).

Clone Project-HomeFlix       
`git clone https://github.com/Seil0/Project-HomeFlix.git`

go to the root folder of Project-HomeFlix and execute the following command      
`mvn package`

The final package can be found in /target.     

If you want to use the omdb API you'll need to add a `apiKeys.json` in /resources
``` json
{
    "omdbAPIKey":"YOURKEY",
    "tmdbAPIKey":"YOURKEY"
}
```

## Used libraries and apis
* JFoenix: https://github.com/jfoenixadmin/JFoenix
* minimal-json: https://github.com/ralfstx/minimal-json
* sqlite-jdbc: https://github.com/xerial/sqlite-jdbc
* apache commons io: https://commons.apache.org/proper/commons-io/
* Apache Log4j 2: https://logging.apache.org/log4j/2.x/
* OMDb API: https://www.omdbapi.com/

## Series support
The series support is currently wip, it is divided in two parts.
1. Series support for local files
If you want HomeFlix to automatically detect the series correctly you must use the following **folder** structure:
* **Main Film-Directory**
   * Film 1
   * Film 2
   * **Series Name**
      * **Season 1**
         * Episode 1
         * Episode 2
      * **Season 2**
   * Film 3

2. Series support for streaming

soon

## Naming-schema
Project-HomeFlix versions are named after a special naming schema.
The first part of the code name is plasma/glowing/solidify/fossilized, the second part is a random word.
Plasma will always be the latest major version, glowing, solidify and fossilized are minor versions.
For example the "cow" series:
* plasma cow
  * glowing cow
    * solidify cow
      * fossilized cow

A new name is always used with a new version, but a new version doesn't always get a new code name. HomeFlix versions are always named after an animal species or mythical creatures. It must not be obvious.

Code Names:
* bucket (0.3.7 - 0.4.0)
* cow (0.5.0 - 0.5.2)
* vampire (0.6 series)
* dragon (0.7 series)
* troll (0.8 series)
* klimpaloon (0.9 series)

#homeflixisbetterthannetflix