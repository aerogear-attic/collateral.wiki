###Aerogear.js
* Submit to Bower registry after 1.0? or now? - http://twitter.github.com/bower/
* Remove stores option from Pipeline:Rest read method before 1.0.0.Final?
 * It will be replaced by SyncManager later so we can avoid the need for deprecation by removing it now.

###AeroGear-iOS
* CoreData: Adding a tiny wrapper around AFIncrementalStore (```AeroGear-Store```)
 * Demo that shows the usage of CoreData (plain and/or with ```UIManagedDocument```)
* OTP: Demo done (mostly)
 * Demo needs to pull in latest changes that fixes [AEROGEAR-700](https://issues.jboss.org/browse/AEROGEAR-700)
* Filtering
 * done on Christos' branch
 * We need to see if the ```NSPredicate``` is a good API to be used 

###Aerogear-Controller
* Paging
  * [AEROGEAR-645](https://issues.jboss.org/browse/AEROGEAR-645)
* Support for primitive types as endpoint method parameters.
  * should this be supported?

###Aerogear-Android
 * Ergonomics 
 * Updating TODO
   * Is the controller todo app running paging/filtering?
 * Looking up sycing with local data store.