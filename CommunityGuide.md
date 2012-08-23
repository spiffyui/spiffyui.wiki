Welcome to the Spiffy UI community.  Our goal is to create a beautiful, fast, maintainable application framework for GWT and REST.  This page shows you the procedures and practices for contributing to the Spiffy UI project.

# General Overview 

All code in Spiffy UI must build and run. This sounds obvious, but we need all code to build and run on all of our supported browsers and servers before it can become part of the framework.

Spiffy UI code must also be:

*Well formatted* All Java code must pass 100% percent of all Checkstyle checks and all JavaScript code must pass JSLint with no warnings. Both of these are included in the build.

*Generic* Projects like this get bloated really fast if we're not careful. Everything we take into the project must be generically usable.

*Bounded* Spiffy UI is dedicated to modularity. Every piece of code must have clear boundaries.

*Internationalized* All strings must be in resource bundles, all dates and currencies must be localizable, and all encodings should be UTF-8.

*Independent* Spiffy UI runs against REST endpoints written on any server so your contribution can't rely on any Java on the server.

*Well documented* Every class and interface in Spiffy UI must have well written and complete JavaDoc.

*Fast* Spiffy UI wants to make every page load in under 1.5 seconds. That means each component must be fast.

*Cross-browser* Spiffy UI supports the following browsers:

   * Firefox
   * Google Chrome
   * Internet Explorer 7, 8, and 9
   * Safari 4 and 5
   * Opera 10 and 11
   * Dolphin 4.5

All code in the Spiffy UI framework must function correctly on all of these browsers.

*Unit tested* All new code should include unit tests where appropriate. 

# Community Roles 

Within the Spiffy UI community there are the following roles:

## Committer 

Committers may change source code and wiki pages for the entire project.  
  
## Release Manager 

Release managers may deploy to SpiffyUI.org and release new versions of the Spiffy UI framework to Maven central.

## Administrator 

Administrators may create committers, release managers, and other administrators.

# Server-side Requirements 

The Spiffy UI framework is a client-side framework and works independently of server-side technologies.  There are Spiffy UI applications written using Java, PHP, and Erlang servers.  

All code added to the Spiffy UI framework must be server agnostic.  When server-side code is required it must be specifically documented and be replaceable with multiple technologies.

# Source Code 

## Localization 

Spiffy UI supports multiple languages and all code must be localizable.  All date, times, currencies, numbers, and strings which are potentially visible to the user must account for localization.

### Localized Strings

The Spiffy UI framework localizes all strings using the GWT _Message_ interface.  This interface provides a properties file and a Java file containing string keys and values.  

The framework has very few strings and they are all located in the org/spiffyui/client/i18n package.  

In addition to localizing strings all strings must be replaceable.  That means code using the framework must be able to change any of the strings without changing the framework code.  This supports projects that use other localization mechanisms.

String replacement may be as easy as a method to set a specific string.  When many strings are required a helper may be used.  The <a href="http://www.spiffyui.org/javadoc/org/spiffyui/client/login/LoginStringHelper.html">LoginStringHelper</a> class is a good example of a string helper.

### Localizing Large Blocks of HTML 

The Spiffy UI application includes large blocks of text and HTML which aren't easily stored in property file formats.  These strings are stored in separate HTML files and imported into the GWT project with the <a href="http://www.spiffyui.org/#b=speed">HTMLProps</a> task.  

This task supports localization via locales in the file name.  For example, foo_en.html would contain the HTML string in English and foo_fr.html would contain the string in French.

The HTMLProps task is part of the Spiffy UI framework, but the HTML files and their contents are only part of the Spiffy UI application.

### Localized Dates and Times 

All dates and times must also support localization.  This includes date strings and date and time formats.  All dates sent between the Spiffy UI client and server must use <a href="http://en.wikipedia.org/wiki/Epoch_date">epoch</a> date format and should be represented with the <a href="http://www.spiffyui.org/javadoc/org/spiffyui/client/JSDateUtil.html">JSDateUtil</a> helper class.

### JavaScript Localization 

The Spiffy UI localization practices also extend to any JavaScript code or libraries included in the Spiffy UI framework.  This mostly applies to date and time handling since JavaScript libraries in the Spiffy UI project are discouraged from including strings visible to the user.  

JavaScript libraries requiring different files based on locale should include the localized resources in the spiffyui/src/main/js/lib/i18n directory so they are served with the <a href="http://www.spiffyui.org/javadoc/org/spiffyui/server/JSLocaleServlet.html">JSLocaleServlet</a>.  Server-side resources must use an HTTP redirect to return localized resource instead of embedding them in the initial request.

## Code Formatting 

Spiffy UI uses a standard code format for all Java code in the project.  This format is enforced by <a href="http://checkstyle.sourceforge.net/">Checkstyle</a>  using our <a href="http://spiffyui.googlecode.com/svn/trunk/spiffyui-app/build/checkstyle_checks.xml">code checks</a>.  

There are a lot of checks in here, but the basics are most braces on the same line, no spaces after parenthesis, no tab characters, and everything public needs JavaDoc.  We mostly follow the <a href="http://www.oracle.com/technetwork/java/codeconvtoc-136057.html">Oracle Java coding style guidelines</a>. The code looks like this:

<pre>
public class Index implements EntryPoint
{
    /**
     * The Index page constructor
     */
    public Index()
    {
        if (condition) {
            // do some work
        }
    }
</pre>

Checkstyle checks are run as part of each build and every Checkstyle warning generates a build error.  That means if your build works then you're all set.

If you use Eclipse we also have an [Eclipse code style configuration](http://www.zackgrossbart.com/extras/sonar/EclipseCodeStyle.xml) file.

## Style 

The Spiffy UI application which runs [SpiffyUI.org](http://www.spiffyui.org) contains large amounts of text.  Text in this application follows the [Chicago Manual of Style](http://en.wikipedia.org/wiki/The_Chicago_Manual_of_Style).  If you don't have a copy please feel free to ask questions on the mailing list.

# Licensing 

All code in the Spiffy UI framework is released under the <a href="http://www.apache.org/licenses/LICENSE-2.0.html">Apache 2.0 license</a>.  Any code contributed to the framework, the application, or the official samples must use that license.

## Using External Code 

External code and projects may be used in the Spiffy UI framework as long as that code is open source and is released with a license that does not conflict with the Apache 2.0 license.  

All external open source projects must be listed in the <a href="http://www.spiffyui.org/#b=license">Spiffy UI license page</a>.

## No GPL Code 

The Spiffy UI framework must not contain any code that is licensed exclusively under the GPL license.  This license is not compatible with our use of the Apache 2.0 license or with our goal of being used by commercial software projects.

# Releases and Branching 

## SpiffyUI.org 

SpiffyUI.org is a DNS alias to a version of the Spiffy UI application hosted on Google App Engine.  You can access it directly at <a href="http://spiffyui.appspot.com/">spiffyui.appspot.com</a>.  

The App Engine version of the application works almost the same as the regular version, but it is prevented from making external HTTP requests.  This prevents the authentication example and the authentication test harness from working.  There is some extra logic in the application to disable these buttons to prevent errors.

Another result of not making external HTTP requests is errors when trying to load certain classes.  These errors will prevent the application from start up on Google App Engine.  To avoid these errors we use a special web.xml file located at:

<pre>
    spiffyui-app/src/main/webapp/WEB-INF/web-ae.xml
</pre>

Google App Engine also requires a special configuration file name appengine-web.xml.  The appengine-web.xml for Spiffy UI is located at:

<pre>
    spiffyui-app/src/main/webapp/WEB-INF/appengine-web.xml
</pre>

Deploying to Google App Engine requires a directory structure rather than a WAR file.  The _package-appengine_ build target will create the correct directory structure and print out instructions for deploying the application to SpiffyUI.org.
