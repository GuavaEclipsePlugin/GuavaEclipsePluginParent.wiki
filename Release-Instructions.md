_somehow the maven release plugin does not work with tycho plugin and thats why releasing are still manually jobs_


    ######################
    # release the plugin #
    ######################
    # change update site location
    # during snapshot it points to https://dl.bintray.com/guavaeclipseplugin/GuavaEclipsePlugin/SNAPSHOT/latest/
    # for releases it should point to
    # https://dl.bintray.com/guavaeclipseplugin/GuavaEclipsePlugin/latest/
    ######################################################################
    mvn tycho-versions:set-version -DnewVersion=1.0.2
    git commit -a -m "prepare release 1.0.2"
    git push
    mvn clean deploy
    # TODO upload created files to sourceforge...
    git tag -a 1.0.2 -m "tag release 1.0.2"
    git push origin 1.0.2
    # upload created zip file manually to releases page
    
    # set update site back to snapshot
    mvn tycho-versions:set-version -DnewVersion=1.0.3-SNAPSHOT
    git commit -a -m "prepare next development release"
    git push
    
    ########################################
    # rollback the last release the plugin #
    ########################################
    git tag -d 1.0.2
    git push origin :refs/tags/1.0.2
    mvn tycho-versions:set-version -DnewVersion=1.0.2-SNAPSHOT
    git commit -a -m "rollback release 1.0.2"
    git push
