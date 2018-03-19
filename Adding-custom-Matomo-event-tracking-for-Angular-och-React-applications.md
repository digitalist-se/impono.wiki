If you are using custom webb applications, you will need to be aware of that these applications are normally not sending real page views to you tracking system when you are using the application. Instead you often see contextual links in the browser window.
For instance you application might be running on:
/my-app 
This means that if you implement Matomo via the Tag Manager, you will see pageviews reported in this page but probably not much more reported.

The reason for this is that there are no real pageviews under the hood even though it looks like there is.
You can probably see that the url is chanaged in the browser window like this:

/my-app#/start
/my-app#/start
/my-app#/media

etc

The **#** sign is the root of you appllication, but /start, /my-page and /media will never show up in your analytics software. Luckily there is ways to achieve this.

This is an working example for an Angular application, that will send page views to Matomo on the event hashchange.

********
<script>
//Custom code to send URL and title from URL routes in the app
window.addEventListener('hashchange', function() {
            var _paq = window._paq || [];
            var url = window.location.hash.substr(1);
            _paq.push(['setCustomUrl', window.location.hash.substr(1)]);
            _paq.push(['setDocumentTitle', url.substring(url.lastIndexOf("/") + 1, url.length)]);
            _paq.push(['trackPageView']);
});
</script> 
*********

This code is running as a Tag that is triggerd on all pages where the webb-app is running. 
Note: That you will have to implement Matomo as well the example above will not work without having Matomo initiated. 