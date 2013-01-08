# aerogear team meeting

## 1.0.CR1 release

- JIRA [review](https://issues.jboss.org/issues/?jql=fixVersion%20%3D%20%221.0.0.CR1%22%20AND%20project%20%3D%20AEROGEAR%20AND%20resolution%20%3D%20Unresolved%20ORDER%20BY%20priority%20DESC)
- targeted deliverables
- status

## Controller

- SwitchYard/Camel Integration - https://gist.github.com/4152998

## iOS

- CoreData
 - AGCoreDataHelper 
 - AGUIManagedDocument (requires local and remote... + sync)... Move to 2.0 ? 
- API overhaul
 - feedback from the "community" has been addressed, API changes are merged
- persistent store for OTP secrets
 - Christos will work on a (very) simple (file-based) pers. store

## Security

- Camel only supports Spring Security and Apache Shiro, currently we don't have the same support on PicketLink (http://lists.jboss.org/pipermail/security-dev/2013-January/000642.html)

## JavaScript

- OTP Status (Bruno is not working on it, because he's a slacker)
 - The JavaScript workflow is completely different from iOS and Android, it must be defined before start the implementation
 - Kris can jump in and help if necessary

## Android 
 - Add Paging to TODO
 - Get PR ready for AEROGEAR-xxx (SQL Store)

## Misc

- Re-schedule meeting (conflicts with JBoss R&D)

