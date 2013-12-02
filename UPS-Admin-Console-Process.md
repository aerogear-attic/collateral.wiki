## Manual Steps

Before integrating a new version of [aerogear-unifiedpush-server-admin-ui](https://github.com/aerogear/aerogear-unifiedpush-server-admin-ui) into the [aerogear-unifiedpush-server](https://github.com/aerogear/aerogear-unifiedpush-server) it needs to be released which means : 

* Run ``` grunt ``` to generate a distribution.

* Change version in package.json to a stable version (i.e 0.0.10).

* Tag with this version.

* Bump to next development version (i.e 0.0.11-dev).

* Commit the release version, the tag and the next dev version (2 commits and 1 tag)

Once this done, the ``` dist ``` folder needs to be copied into the ``` webapp ``` folder of the Unified Push Server repository : 

* Create a branch in UPS.

* Copy ``` dist ``` folder from the Admin UI repository to the ``` webapp ``` folder of the Unified Push Server repository.

* Commit and/or Add changes.

* Push to remote

* Open a PR.
  

## Using the Grunt Task

As you can see, there are quite a lot of manual steps to perform a release. Therefore, a new Grunt task has been introduced : ``` release ```.
By typing ``` grunt release ``` all the steps described above will be done automatically for you, except pushing your changes to the remotes and open the Pull Request.
A prompt will be displayed for the tag and the next version, using the default computed for you should be okay in the most cases.

Please be sure to have a local Unified Push Server Repository in a clean state.


