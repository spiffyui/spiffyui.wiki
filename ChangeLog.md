1.6
--------------------------------------

  * The Spiffy UI Maven plugin is now sorting all CSS and JavaScript files alphabetically before it sends them to their respective compressor utilities.  This makes sure you get a consistent file order on all operating systems.

  * The MVSB control is now properly URL encoding all values to you don't run into trouble searching for values with extended characters in them.

  * Upgraded to jQuery UI 1.11.2.

1.5
--------------------------------------

  * The sliding grid control is now handling the layout properly when you have wide cells and big cells as the last cell in a column.
  * We are now showing a better error message when you try access the oauth.html file and it's not in an iFrame.
  * Upgraded to GWT 2.6.1.  
  * The RESTility class is now handling empty error responses in a better way with a new type of RESTException.
  * Updated to jQuery 2.1.1.
  * Spiffy UI is now being more careful about logging messages to the browser console to avoid a problem in IE 9.
  * We are now using a short date format for the dates in Spanish and Portuguese since our date library can't handle the proper long date format because of the 'de' in the middle.

1.4
--------------------------------------
  * The MVSB control will no longer lose focus while updating.
  * We're now using Checkstyle version 5.7.
  * Fixed a lot of deprecated compiler warnings when we upgraded to GWT 2.6.
  * We are now showing the paging controls properly in the MVSB control when the page count equals the total count.
  * Upgraded to jQuery 2.1.0.
  * We're avoiding a couple of potential XSS issue in the message util class.

1.3
--------------------------------------
  * This version has just a few bug fixes in the MVSB control and the OAuth support.

1.2
--------------------------------------
  * Upgraded to GWT 2.5.1
  * Upgraded to jQuery 2.0.3.
  * Upgraded to jQuery UI 1.10.3.
  * Migrated the Spiffy UI source code over to GitHub.
  * Added support for OAuth 2.0 client authentication.
  * Fixed a couple of dozen small bugs around OAuth integration, UI issues, and general stability.

1.1
--------------------------------------

  * Upgraded to jQuery 1.7.2 and jQuery UI 1.8.18.
  * Fixed bug 37 so we are hiding error messages when we refresh the page.
  * Enhanced the multi-value suggest box to show selected items in a customizable way and added ways to set/get or add selected options

1.0.4
--------------------------------------

  * We are now making sure that RESTExceptions only require a code and not a subcode or a reason.  
  * Fix for bug 36 which enables proper hour and minute parsing for the TimePickerTextBox.

1.0.3
--------------------------------------

  * Fix for bug 35 which handles error messages for bad logins in Chinese Taiwan locale.

1.0.2
--------------------------------------

  * Made the container ID of the multi-value suggest box available to other classes.
  * Bug 34.  Fixed the way Spiffy UI reads localized message bundles so we can properly handle Taiwanese Chinese.
  * Improved the date handling of dates and times in Chinese locales.

1.0.1
--------------------------------------

  * It's now possible to store the localization JavaScript files at any location in the WAR when implementation custom locale choosers.
  * The authentication servlet is now handling white list URL verification properly when one URL is using the default port and the other isn't.
  * Spiffy UI is not accessing JQuery using the full jQuery variable so Spiffy UI applications can use JQuery compatibility mode.
  * Upgraded to Closure Compiler version r1810.

1.0
--------------------------------------

  * Added embedded debug modes for the Ant and Maven projects from the Spiffy UI project creator so you can run a Spiffy project without needing to run Jetty on the command line.
  * Improved the multi-value select box to support bubbles and better selection UI.
  * Fixed the classpaths in the Eclipse project for the Spiffy UI project generator files.
  * Added a lot of testing and and stability.

0.7.9
--------------------------------------

  * Upgraded to Checkstyle version 5.4
  * Upgraded to JQuery version 1.7.1
  * Added the new HistoryTokenListener interface to allow more generic handling of browser history and bookmarking.
  * Added a new expanding text area widget which grows to show all of the text as the user types.
  * Added a new toggle listener to the SlideDownPrefsPanel.
  * Added a new JSLint mojo to the Spiffy UI Maven plugin which allows more configurations and more checking of the JavaScript in a project including excluding files from the JSLint process.
  * Added a new stubs directory to the Maven project layout which supports JSON stubs for unit testing and mock AJAX implementations.
  * Upgraded to version r1741 of the Google Closure Compiler.