## 1.0.CR1 release

* [JIRA] (https://issues.jboss.org/issues/?jql=fixVersion%20%3D%20%221.0.0.CR1%22%20AND%20project%20%3D%20AEROGEAR%20AND%20resolution%20%3D%20Unresolved%20ORDER%20BY%20priority%20DESC)
	* Deadline for review
        - Thursday end-of-day?
	* Don't forget to review unassigned issues
* Targeted deliverables
* Status

## 1.0.CR2 release Feb 15th week

* Updating the bits to Picketlink final

## 1.0.Final release Feb 22nd week

* Collateral docs, project templates, support material, etc will be released following the deliverables (to have actual bits to point to)

	* Actions:
		- jira (kris)
    	    - Getting started revamp
    	    - Site review
		- warn security guys that their release is a blocker to us (qmx)

## Controller (delayed for the next week, Dan is on NHO)

* SwitchYard/Camel Integration - https://gist.github.com/4152998

## iOS

* CoreData
	* AGCoreDataHelper
	* AGUIManagedDocument (requires local and remote... + sync)... Move to 2.0 ?
action: move to 2.0

* API overhaul
	* Feedback from the "community" has been addressed, API changes are merged

* Persistent store for OTP secrets
	* Christos will work on a (very) simple (file-based) pers. store
		* sandboxed per app

## Security

* Camel only supports Spring Security and Apache Shiro, currently we don't have the same support on PicketLink (http://lists.jboss.org/pipermail/security-dev/2013-January/000642.html) - move to 2.0, we also won't meet the deadline
* We can't meet the deadline for 1.0 because PicketLink will be released on 15 Feb 2013 (https://docs.jboss.org/author/display/PLINK/PicketLink3.0-Roadmap?_sscc=t)


## Android

* Add Pagination to TODO
* Get PR for SQLStore finished
* Passos has been working on OTP demo (https://github.com/danielpassos/aerogear-otp-android-demo)

## JavaScript

* OTP Status (Bruno is not working on it, because he's a slacker) ->>>> shift to SUP
	* The JavaScript workflow is completely different from iOS and Android, it must be defined before start the implementation
	* Kris can jump in and help if necessary
		* Action: move to 2.0 - punt!
		* SMS is good for food

* Custom Build / UI (Luke)
	* Action: aerogear-dev discussion on it

* Convert all JS to Perl

## Misc

* Re-schedule meeting (conflicts with JBoss R&D)
	* Action: move to monday

* Licensen 2012-2013?
	* Action: qmx will fix it (someday)
