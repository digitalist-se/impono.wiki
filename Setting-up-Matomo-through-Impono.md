To get Matomo up and running through Impono, there are several ways to manage that.

**Easy implementation**
You can either use the pre built tag for Matomo (still called Piwik) in the interface and just enter a **Site-url** (the domain your Matomo is running on) and the **Site-id**, the unique id your site get in Matomo after you create it.

**Advanced implementation **
To be able to adjust your Matomo tracking a bit more you can implement Matomo through using a **Asynchronous custom HTML tag**. The benefit of using this tag is that you can adjust how your tracking is implemented in detail. [Go here for a full Matomo tracking description](https://developer.matomo.org/guides/tracking-javascript-guide)

**Triggers for Matomo tracking**
If you don´t have any special cases, Matomo should be running on All pageviews. 
To accomplish this add a new trigger and name it "All pageviews".

