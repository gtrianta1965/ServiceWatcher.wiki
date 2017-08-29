<div align="center">

# Maven Deployment

</div>

***

_**`./rebuild.sh `**_ 

The above script cleans, compiles and fetches projects' dependencies using Maven.

***

_**`./deploy.sh <path> `**_ 

 * Takes a path as a parameter (relative or full-path)
 * Runs rebuild.sh
 * Creates a folder structure at the specified path
   * \<path>/ServiceWatcher/target/lib 