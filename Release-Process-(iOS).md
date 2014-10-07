## Requirements

* Have gpg-agent installed, configured and running. One way to be sure to check if your gpg agent is running correctly is to encrypt and decrypt a file, using the ```gpg``` tool, don't forget to pass the ```--use-agent``` option, you should be prompted with a dialog (depending on your OS asking for your pass phrase). Now try to decrypt again, you hsould not be asked again for your pass phrase : your agent is working.

## Release process

### Preparation

Once the code is ready to be released, create a _branch_ that indicates the version, e.g. ```0.5.0-release``` (if no work, PR need to be merge in master we can stick to master branch) and send a heads-up (or vote) email to the mailing list asking to test the bits before we do release.

The email should contain a list of the fixes that went in (e.g. ```git changelog``` or _JIRAs_ solved in the release)

After 72 hours, if no feedback is provided (lazy consensus), we can perform the actual release

### Perform

After a successful vote, it's time to get the bits out:

1. Update library Cocoapods Podspec with the correct version number. In particular the fields:

        s.version      = "x.y.z"
        s.source       = { :git => '<github lib url>', :tag => 'x.y.z' }
2. *git tag -s x.y.z <commit_SHA_of_the_last_relevant_commit_to_be_in_the_release> -m "signed MY ARTIFACT x.y.z tag"*

      
* Verify that you really singed the tag, by executing ```git tag -v x.y.z```. The output should be similar to:

        object ac05cd2a4ed8b6ef354acdf17fff321f33548997
        type commit
        tag 0.2.1
        tagger Matthias Wessendorf <matzew@apache.org> 1375864277 +0200

        signed unified push java client 0.2.1 tag
        gpg: Signature made Wed Aug  7 10:31:17 2013 CEST using DSA key ID 1CE17EDC
        gpg: Good signature from "Matthias Wessendorf <matzew@apache.org>"
        

3. *git push origin x.y.z*

* If all went OK, push the tag and delete the "release branch" that was used for testing

4. *pod trunk push*

```pod trunk push AeroGear.podspec```

* This will push the podspec on the Cocoapods repo making it available for use. If all went OK, do the announcement email that there is a new release available. Go and check:

http://cocoapods.org/?q=aerogear

5. Update Podfile of all relevant demos that use the library with the correct version

## Release process  for 2.0 without cocoapods

Remove the steps with cocoapods, for now no binary/src distribution.
Tagging is releasing.
NOTE: we're looking at improving it for next releases

