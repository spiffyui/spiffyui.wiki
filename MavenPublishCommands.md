# Overview 
Spiffy UI publishes two primary artifacts, _spiffyui.jar_ and _spiffytasks.jar_, to the Sonatype Nexus server.    Each primary artifact also has a supporting javadoc and sources jars.  Below are examples using the _raw_ maven commands, or alternative convenience build targets.

# Snapshot Deployment 
The snapshot versions are volatile releases that occur while development continues towards a milestone.  The following commands can be used to publish the snapshots of each artifact.

_*Assumptions*: The person running these commands has a *server* section in their ~/m2/settings.xml with an id of *sonatype-nexus-snapshots*, and that their sonatype JIRA credentials are mentioned in that same server section._

## Raw Maven 
The Ant tasks JAR (spiffytasks.jar)
<pre>
mvn deploy:deploy-file -Dfile=spiffyui/dist/spiffytasks.jar -DpomFile=spiffyui/build/pom-tasks.xml -Dsources=spiffyui/dist/spiffytasks-source.jar -Djavadoc=spiffyui/dist/spiffytasks-javadoc.jar -DrepositoryId=sonatype-nexus-snapshots -Durl=https://oss.sonatype.org/content/repositories/snapshots
</pre>

The main framework JAR (spiffyui.jar)
<pre>
mvn deploy:deploy-file -Dfile=spiffyui/dist/spiffyui.jar -DpomFile=spiffyui/build/pom.xml -Dsources=spiffyui/dist/spiffyui-source.jar -Djavadoc=spiffyui/dist/spiffyui-javadoc.jar -DrepositoryId=sonatype-nexus-snapshots -Durl=https://oss.sonatype.org/content/repositories/snapshots
</pre>

## Ant Build target: deploy-snapshot 
The raw maven commands are wrapped in the build target *deploy-snapshot*.

### Default Invocation 
This is executed from the trunk folder and will use your default maven settings file, _~/.m2/settings.xml_.
<pre>
ant deploy-snapshot
</pre>

### Overriding settings.xml 
If you need to use a custom maven settings file.
<pre>
ant deploy-snapshot -Dmaven.settings=/cloudbees/sonatype-settings.xml
</pre>
----
# Staging a Release 
Once a milestone has been reached and the project team decides to go with a final version of the point release artifacts, we use the Sonatype release staging area as the initial step before moving the artifacts to maven central.  The following commands can be used by a team member to publish released versions of the artifacts to the staging area.

## Raw maven 
### spiffytasks.jar 
The Ant tasks JAR (spiffytasks.jar)
<pre>
mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=spiffyui/dist/pom-tasks.xml -Dfile=spiffyui/dist/spiffytasks.jar -Pgpg
</pre>

The Ant tasks javadoc JAR (spiffytasks-javadoc.jar)
<pre>
mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=spiffyui/dist/pom-tasks.xml -Dfile=spiffyui/dist/spiffytasks-javadoc.jar -Dclassifier=javadoc -Pgpg
</pre>

The Ant tasks sources JAR (spiffytasks-source.jar)
<pre>
mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=spiffyui/dist/pom-tasks.xml -Dfile=spiffyui/dist/spiffytasks-source.jar -Dclassifier=sources -Pgpg
</pre>

### spiffyui.jar 
The framework JAR (spiffyui.jar)
<pre>
mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=spiffyui/dist/pom.xml -Dfile=spiffyui/dist/spiffyui.jar -Pgpg
</pre>

The framework javadoc JAR (spiffyui-javadoc.jar)
<pre>
mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=spiffyui/dist/pom.xml -Dfile=spiffyui/dist/spiffyui-javadoc.jar -Dclassifier=javadoc -Pgpg
</pre>

The framework sources JAR (spiffyui-source.jar)
<pre>
mvn gpg:sign-and-deploy-file -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging -DpomFile=spiffyui/dist/pom.xml -Dfile=spiffyui/dist/spiffyui-source.jar -Dclassifier=sources -Pgpg
</pre>

## Ant Build target: deploy-staging 
The raw maven commands are wrapped in the build target *deploy-staging*.

### Default Invocation 
This is executed from the trunk folder and will use your default maven settings file, _~/.m2/settings.xml_.
<pre>
ant deploy-staging
</pre>

### Overriding settings.xml 
If you need to use a custom maven settings file.
<pre>
ant deploy-staging -Dmaven.settings=/cloudbees/sonatype-settings.xml
</pre>

_*Assumptions*:_

1. The person running these commands has a *server* and a *profile* section in their ~/m2/settings.xml with an id of *sonatype-nexus-staging* and *gpg* respectively.
<pre>
&lt;settings&gt;
  &lt;servers&gt;
    &lt;server&gt;
      &lt;id&gt;sonatype-nexus-staging&lt;/id&gt;
      &lt;username&gt;your-nexus-username&lt;/username&gt;
      &lt;password&gt;your-nexus-password&lt;/password&gt;
    &lt;/server&gt;
  &lt;/servers&gt;
  &lt;profiles&gt;
    &lt;profile&gt;
      &lt;id&gt;gpg&lt;/id&gt;
      &lt;properties&gt;
        &lt;gpg.passphrase&gt;xxxxxx&lt;/gpg.passphrase&gt;
      &lt;/properties&gt;
    &lt;/profile&gt;
  &lt;/profiles&gt;
&lt;/settings&gt;
</pre>

2. That they have also generated their pgp keys and other prerequisites that are described in the [https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide](Sonatype Maven Repository User Guide).

### Releasing the repository 

Once you've deployed the staging repository you have the option to review the artifacts before releasing them to Maven central.  You must log into the [https://oss.sonatype.org](Sonatype Nexus server), navigate to the staging repositories, and close the repository.  At this point you can test the artifacts and make sure they are ready for release.  

Once you've tested the artifacts and are satisfied you're ready to release you can log into the Sonatype Nexus again and release the repository.  At this point the artifacts will be scheduled for synchronization to Maven central.  The complete synchronization process typically takes a few hours.
