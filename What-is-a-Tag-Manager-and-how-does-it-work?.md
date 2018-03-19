
The tag Manager is basically web technology add-on management system. You can centralise and manage access to you add ons in one place instead of adding snippets and code into you version controlled webb application.
This means that you can apply quick changes without having to go through slow development cycles once you have your Tag Manager implementation in place.

Tag Managers are used to:
Add your tracking code for products like Matomo, Google Analytics, Hotjar, Site Improve, Adobe Analytics etc.
More or less any product that can be implemented with a code snippet could be implemented vie the Tag Manager.

## Basic concepts of a Tag Manager
The Tag managers has 3 basic components that you work with after it has been implemented.

Tags, Triggers and Variables.

### Tags
Tags are your code snippets, that you want to execute on your website.

### Triggers
Triggers are kind of self explaining. Triggers define when your Tags are executed. 
Triggers can be based on URL´s or on other events happening on the page, like a click on a specific element.

A URL based example could be that you want to add a customer chat-bot window to all you product pages.
Then you can create a tag (containing the chat bot implementation) and then trigger that TAG with a Trigger that will match the following url pattern: /products/*

### Variables
Variables are used to refer to information that is used over an over again. An example could be the page title. Instead of writing document.title every time you want to access that you can have a variabel named **pageTitle** that you can refer to. in your tags and triggers.
The obvious benefit of doing so is that maintaining your tag implementations will be much more structured and easy to maintain. If you for example notice that you need to change how the pageTitle is formated you can do this for all your tracking tags just by changing how your Variable is configured. 



