# a few notes from maven release process

## Requirements

* Have gpg-agent installed, configured and running

## Release snapshots

    mvn gpg:sign-and-deploy-file \
        -Dfile=target/mycool-artifact-0.x.0-SNAPSHOT.jar \
        -Durl=https://repository.jboss.org/nexus/content/repositories/snapshots/ \
        -DpomFile=pom.xml \
        -DrepositoryId=jboss-snapshots-repository

## Release process

1. *mvn release:prepare*

        mvn release:prepare

2. Push the tags

3. Run Maven *perform*

        MAVEN_OPTS="-DperformRelease=true -Dgpg.useagent=true" mvn release:perform

4. Push the changes performed by maven plugin

        git push origin *your tag goes here*
        git push origin master
        
4. Stage on Nexus
5. Communicate on the mailing list