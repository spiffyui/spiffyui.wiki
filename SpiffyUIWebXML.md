# Spiffy UI Framework web.xml options 

Spiffy UI is a flexible framework that allows you to use only the pieces you want.  Many of the pieces are included in the web.xml for your application.  This document shows your an annotated example of the web.xml file for the Spiffy UI application.

## welcome-file-list 

The welcome file list defaults the application to index.html.

<pre>
&lt;welcome-file-list&gt;
    &lt;welcome-file&gt;index.html&lt;/welcome-file&gt;
&lt;/welcome-file-list&gt;
</pre>

## SampleInitListener 

The `SampleInitListener` allows us to bind our own `AuthURLValidator`.  This validator works with the authentication proxy used by Spiffy UI.  This proxy makes it possible to make authentication requests to external servers following the <a href="http://spiffyui.org/#b=auth">Spiffy UI authentication recommendations</a> without running into <a href="http://en.wikipedia.org/wiki/Same_origin_policy">same origin policy</a>.  

This proxy introduces a potential security problem since it could forward malicious requests to remote servers.  The solution is a <a href="http://en.wikipedia.org/wiki/White_list">white list</a> of servers that the proxy will contact.  By default the Spiffy UI authentication proxy only allows requests to the local server.  This can be changed by implementing the `AuthURLValidator` interface.

The Spiffy UI application registers this interface with the `SampleInitListener`.

<pre>
&lt;listener&gt;
    &lt;listener-class&gt;org.spiffyui.spsample.server.SampleInitListener&lt;/listener-class&gt;
&lt;/listener&gt;
</pre>

## filter 

The `SampleLocaleFilter` injects the correct <a href="http://en.wikipedia.org/wiki/Locale">locale</a> into the page so GWT will use the correct language based on the browser settings.  This follows the <a href="http://spiffyui.org/#b=l10n">Spiffy UI localization recommendations</a>.

<pre>
&lt;filter&gt;
    &lt;description&gt;Filter to choose the best-match locale from the supported locales for GWT&lt;/description&gt;
    &lt;filter-name&gt;SampleLocaleFilter&lt;/filter-name&gt;
    &lt;filter-class&gt;org.spiffyui.spsample.server.SampleLocaleFilter&lt;/filter-class&gt;
&lt;/filter&gt;
</pre>

## filter-mapping 

This mapping adds the `SampleLocaleFilter` to the index.html file and the other static files that load the Spiffy UI application.

<pre>
&lt;filter-mapping&gt;
    &lt;filter-name&gt;SampleLocaleFilter&lt;/filter-name&gt;
    &lt;url-pattern&gt;/index.html&lt;/url-pattern&gt;
&lt;/filter-mapping&gt;
</pre>

## AuthServlet 

The `AuthServlet` is an authentication proxy for the Spiffy UI framework.  It forwards authentication requests to the authentication server.

<pre>
&lt;servlet&gt;
    &lt;servlet-name&gt;AuthServlet&lt;/servlet-name&gt;
    &lt;servlet-class&gt;org.spiffyui.server.AuthServlet&lt;/servlet-class&gt;
&lt;/servlet&gt;

&lt;servlet-mapping&gt;
    &lt;servlet-name&gt;AuthServlet&lt;/servlet-name&gt;
    &lt;url-pattern&gt;/auth/*&lt;/url-pattern&gt;
&lt;/servlet-mapping&gt;
</pre>

## JSLocaleServlet 

The `JSLocaleServlet` handles localization for the date picker widget, time picker widget, and date libraries available in Spiffy UI.  This servlet determines the correct JavaScript file to give to the client based on their list of preferred locales.  

<pre>
&lt;servlet&gt;
    &lt;servlet-name&gt;JSLocaleServlet&lt;/servlet-name&gt;
    &lt;servlet-class&gt;org.spiffyui.server.JSLocaleServlet&lt;/servlet-class&gt;
&lt;/servlet&gt;

&lt;servlet-mapping&gt;
    &lt;servlet-name&gt;JSLocaleServlet&lt;/servlet-name&gt;
    &lt;url-pattern&gt;/js/lib/i18n/date&lt;/url-pattern&gt;
&lt;/servlet-mapping&gt;

&lt;servlet-mapping&gt;
    &lt;servlet-name&gt;JSLocaleServlet&lt;/servlet-name&gt;
    &lt;url-pattern&gt;/js/lib/i18n/jquery.ui.datepicker.js&lt;/url-pattern&gt;
&lt;/servlet-mapping&gt;
</pre>

Once the servlet has been added to the application the JavaScript files are referenced from the HTML file that servers your GWT application like this:

<pre>
&lt;head&gt;
    &lt;script type="text/javascript" src="js/lib/i18n/date"&gt;&lt;/script&gt;
    &lt;script type="text/javascript" src="js/lib/i18n/jquery.ui.datepicker.js"&gt;&lt;/script&gt;

    ...
</pre>
