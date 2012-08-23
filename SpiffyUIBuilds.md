# Introduction

This page shows you everything you would ever want to know about the Spiffy UI build system.  

<wiki:toc max_depth="1" />

# Running the Build

The Spiffy UI build is simple to run and requires very little environment setup.  The only system requires are a Java JDK version 1.6 or greater and [http://ant.apache.org/](Apache Ant).  The build should run everywhere Ant is supported.  We've successfully run the build on:

   * Fedora
   * Mac OSX
   * Open SUSE
   * SUSE Linux Enterprise Desktop
   * SUSE Linux Enterprise Server
   * RedHat
   * Windows Vista
   * Windows 7
   * Windows XP
   * Ubuntu 11.1

The basic build targets are all, run, and clean.  You can run a basic build from the trunk directory like this:

<pre>
ant clean all run
</pre>

This build uses the build.xml file from the root of the build which acts as a wrapper for other build scripts.


# The Basics

Spiffy UI builds with Apache Ant.  It also uses [http://ant.apache.org/ivy/](Apache Ivy) to integrate with a [http://nexus.sonatype.org/](Nexus) server. 

The build follows these basic logical steps:

   # Setup the build variables
   # Download Apache Ivy if it isn't available
   # Resolve external runtime dependencies
   # Build the Spiffy UI framework
      # Setup framework build variables
      # Resolve external build dependencies
      # Compile Java code
      # Compile and package the [MavenPlugin Spiffy UI Maven plugin]
      # Minimize JavaScript and CSS
      # Generate JavaDoc
      # Generate JARs
   # Define build tasks
   # Package the project templates
   # Compile GWT
   # Compile Java
   # Run Checkstyle
   # Minimized JavaScript and CSS
   # Package the WAR file

That's the basics of the build, now let's look at some of the details.

# File Structure

Spiffy UI is separated into three major sections:

   * Application (the spiffyui-app directory)
   * Framework (the spiffyui directory)
   * Templates (the spiffyui-template-ant and spiffyui-template-maven directories)

The application is what runs on [http://www.spiffyui.org](SpiffyUI.org).  It also manages the build for the framework and the templates.  

The output of all of these builds are JAR files and a WAR file.  SpiffyUI.org runs from a single WAR file named spsample.war.  It is generated here:

<pre>
spiffyui-app/target/spsample.war
</pre>

The Spiffy UI framework build generates the JAR files which are deployed to the nexus server and required in order to use the Spiffy UI framework:

<pre>
spiffyui/dist/spiffytasks-javadoc.jar
spiffyui/dist/spiffytasks-source.jar
spiffyui/dist/spiffytasks.jar
spiffyui/dist/spiffyui-javadoc.jar
spiffyui/dist/spiffyui-source.jar
spiffyui/dist/spiffyui.jar
</pre>

The spiffyui JAR files are the runtime portion of the Spiffy UI framework.  The spiffytasks JARs are the build time [http://www.spiffyui.org/#!b=speed](Ant tasks included with Spiffy UI).

It is important to note that these JARs are the entire Spiffy UI framework.  The contents of the Spiffy UI application and the templates are not official parts of the framework and are not deployed to the Nexus server.

Now let's look at each build step in detail.

## Spiffy UI Application Build 

The Spiffy UI application is built with the following steps and defined in spiffyui-app/build.xml:

### Setup and Resolve 

The first step of the build is to setup the build project properties and use Apache Ivy to resolve the project dependencies.  Spiffy UI uses Apache Ivy to resolve build dependencies and it will automatically download Ivy if it isn't already present.

### Call the Spiffy UI framework build 

The Spiffy UI application depends on the Spiffy UI framework, but it builds it locally instead of downloading it from the Nexus repository.  We'll look at this build in detail in the next section.

### Task Definitions 

The Spiffy UI application uses all of the Spiffy UI Ant tasks, but it must define them before it can use them.  The definition looks like this:

<pre>
&lt;taskdef resource="tasks.properties"&gt;
    &lt;classpath&gt;
        &lt;fileset dir="${spiffyui}/build/lib" includes="*.jar"/&gt;
        &lt;fileset dir="${spiffyui}/dist" includes="*.jar"/&gt;
    &lt;/classpath&gt;
&lt;/taskdef&gt;
</pre>

### Build the Spiffy UI Maven plugin 

The framework build also calls the [MavenPlugin Spiffy UI Maven plugin] build.  This plugin is the only part of the build that uses Maven since you can't build Maven plugins very easily with Ant.  

The Maven plugin source and the build files are located here:

<pre>
spiffyui/build/maven/maven-spiffyui-plugin
</pre>

This build uses a pom.xml file and creates the plugin JAR which is eventually deployed to Maven central and used in the Spiffy UI project creator.

### Package the templates 

The Spiffy UI templates are what drive the Spiffy UI instant project builder on SpiffyUI.org.  These templates don't have any build process of their own, they are just packaged into archives for inclusion in our WAR file.

### Add version info and HTML properties 

The next step is to add the version information for the build.  This includes the date, revision, and other build information that displays in the footer of SpiffyUI.org.

The build version information is generated in a properties file here:

<pre>
spiffyui-app/target/classes/org/spiffyui/spsample/server/buildnum.properties
</pre>

The full buildnum.properties file looks like this:

<pre>
build.date=1306954884346
build.user=zack
build.version=0.7.5
build.revision=1124 
build.revision.date=-1
build.dir=C:\Users\zack\priv_work\spiffyui\spiffyui-app
</pre>

The next step is to generate the properties files for the HTML message bundles.  This is how we incorporate the HTML files into our application so we can load them in GWT.

### GWT compile 

This step compiles our Java code into the GWT HTML files containing our JavaScript and HTML.  All GWT output ends up here:

<pre>
spiffyui-app/target/www/
</pre>

### Checkstyle 

Spiffy UI uses [http://checkstyle.sourceforge.net/](Checkstyle) to enforce coding standards.  The build runs Checkstyle every time and all Checkstyle warnings are build errors.  To say that another way, if you break the Checkstyle rules you break the build.  

You can find out more about our coding styles in the [CommunityGuide Spiffy UI Community Guide].

### Java compile 

Most of our application is written in GWT, but there is some Java code.  This gets compiled into the following directory:

<pre>
spiffyui-app/target/classes/
</pre>

### JavaScript and CSS minimization 

The JavaScript in Spiffy UI is first checked with [http://jslint.com/](JSLint) and then compiled with the [http://code.google.com/closure/compiler/](Google Closure Compiler).  Any errors or warnings from either of these tools will be treated as fatal build errors and will halt the build.

The CSS in Spiffy UI is compressed with the [http://developer.yahoo.com/yui/compressor/](YUI Compressor)

### Package our WAR file 

The last step is to package all of our code into a single WAR file.

### Package for Google AppEngine 

SpiffyUI.org is hosted on Google AppEngine.  Since App engine can't deploy WAR files we have a special build target which generates the directory structure for deploying to AppEngine:

<pre>
ant package-appengine
</pre>

There is also a special target for building the <a href="http://spiffyui-staging.appspot.com/">Spiffy UI staging server</a>.  

<pre>
ant package-appengine-staging
</pre>

Both of these build targets finish by showing instructions for deploying the build files.  You must have permission to deploy to Google AppEngine and you must have the [http://code.google.com/appengine/downloads.html#Google_App_Engine_SDK_for_Java](AppEngine SDK for Java) installed.

## Spiffy UI Framework Build 

The framework build can run stand alone, but it is normally run as part of the application build.  It follows a similar set of steps to the application build with a few additions.

### Generate JavaDoc 

The framework generates JavaDoc which becomes the official [http://www.spiffyui.org/javadoc/index.html](Spiffy UI JavaDoc).  

### Generate JARs 

As mentioned above the Spiffy UI framework build generates the JARs which are deployed to Maven Central.

## Additional build targets 

In addition to building the framework there are a few other targets you can run.

### clean 

<pre>
ant clean
</pre>

This target cleans your working copy and removes all generated objects.

### clearcache 

<pre>
ant clearcache
</pre>

The clearcache target clears out the Ivy cache.  Normally Ivy will only download third-party JARs once and will cache them for future builds.  There are some cases where you would want to clear you cache.  If you ever see strange class cast or class not found exceptions clearing the cache is a good start.

### run 

<pre>
ant run
</pre>

The run target will run the Spiffy UI application on your machine in a web server running [http://jetty.codehaus.org/jetty/](Jetty).  You must build before you can run the application.

# Deploying Spiffy UI

Once you've built Spiffy UI there are two places you can deploy it too.  The first is SpiffyUI.org.  That's mentioned in the deploying to AppEngine higher up in this page.  You must have permission to deploy the application to AppEngine.  If you feel like you need this permission please let us know why on the mailing list.

## Deploying snapshots 

The second type of deployment is publishing artifacts to the Nexus server.  Spiffy UI snapshots are published in the [https://oss.sonatype.org/index.html#nexus-search;quick~spiffyui](Sonatype Open Source Nexus server).  These snapshots are published using the following build command:

<pre>
ant deploy-snapshot
</pre>

You must have deploy permissions to deploy Spiffy UI snapshots.  If you feel like you need permissions please tell us why on the Spiffy UI mailing list.

In order to deploy snapshots you must have [http://maven.apache.org/](Apache Maven) installed and you must configure your credentials in your settings.xml file.  The configuration looks like this:

<pre>
&lt;settings&gt;
  &lt;servers&gt;
    &lt;server&gt;
      &lt;id&gt;sonatype-nexus-snapshots&lt;/id&gt;
      &lt;username&gt;username&lt;/username&gt;
      &lt;password&gt;password&lt;/password&gt;
    &lt;/server&gt;
    &lt;server&gt;
      &lt;id&gt;sonatype-nexus-staging&lt;/id&gt;
      &lt;username&gt;username&lt;/username&gt;
      &lt;password&gt;password&lt;/password&gt;
    &lt;/server&gt;
  &lt;/servers&gt;
&lt;/settings&gt;
</pre>


The [https://spiffyui.ci.cloudbees.com/](Spiffy UI continuous integration server) will deploy snapshots automatically every four hours.

## Deploy final releases 

Once we are ready to deploy a final release version of our artifacts we deploy to the Sonatype staging server.  This will eventually push our artifacts to [http://mvnrepository.com/artifact/org.spiffyui/spiffyui](Maven Central).  

<pre>
ant deploy-staging
</pre>

Just like deploying a snapshot you must have Maven installed and you must have permission to deploy release artifacts.
