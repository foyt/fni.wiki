# Customizing Events

With basic knowledge of HTML, CSS, Jade and JavaScript event organizers can customize the way their event look like.

# What can you change?

Currently only non-administrative views are customizable because administrative views are build with JSF instead of Jade templates and because usually event organizers do not wish to change them (for obvious reasons).

Beyond that most of the UI is customizable because templates can affect content markup, styles and add JavaScript to the pages.  

# What are those Jade templates your are talking about?

Jade is a templating language that can be used to create event markup, styles and scripts.

Jade tutorial can be found from: [http://jade-lang.com/tutorial/](http://jade-lang.com/tutorial/) and language reference from [http://jade-lang.com/reference/](http://jade-lang.com/reference/)

# Template model

All templates have access to following data:
    
    {
      "eventUrl" : "http://event.url", // url of †he event
      "eventName" : "Test Event", // name of the event
      "currentPageId" : "12345",  // id of current page
      "eventDescription" : "description", // event description
      "siteUrl" : "http://www.forgeandillusion.net", // site url (always http://www.forgeandillusion.net in production)
      "contextPath" : "/", // context path (always / in production)
      "user": { // logged user info (available only when user is logged in)
        "id": 123, // id of user
        "displayName": "Display Name", // Display name of user (First and last names or <email address>)
        "firstName": "First", // User's first name
        "lastName": "Last", // User's last name
        "participant": { // Information about participant or null if user has not joined event
          "id": 234, // User participant id
          "role": "PARTICIPANT", // User role in event (one of INVITED, ORGANIZER, PARTICIPANT, BANNED, PENDING_APPROVAL or WAITING_PAYMENT)
        }  
      },
      "pages" : [{ // List of currently visible pages
        "id" : "12345", // id of page
        "urlName" : "testpage", // page url name
        "url" : "http://event.url/pages/testpage", // page url
        "title" : "Test Page", // page title
        "type" : "PAGE", // type of page (one of INDEX, PAGE or MATERIALS)
      }],
      "breadcrumbs" : [ { // current page breadcrumbs
        "type" : "ENVIRONMENT", // breadcrumb type (either ENVIRONMENT or EVENT depending on whether breadcrumb is inside event or not)
        "url" : "http://www.forgeandillusion.net", // breadcrumb url
        "text" : "Forge & Illusion" // breadcrumb text
      }],
      "adminPages" : [{ // admin pages (only when user with permissions to administrate event is logged in)
        "id" : "PAGEID", // id of page
        "path" : "/pagepage", // path to the page 
        "title" : "Page Title" // title of the page
      }]
    }

# Default templates

TODO

# Examples

TODO

# Will there be support for any other templates?

Sure, why not, just add a feature request for your favorite template language and i just might add it some day or better yet, add the support your by your self and create a pull request so i can be pulled to the application it self. (see [Contributing](Contributing) for details)