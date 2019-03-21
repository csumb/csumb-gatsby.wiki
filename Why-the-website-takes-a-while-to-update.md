Whether you are editing a page, or updating your profile, you want that information to be available quickly. We use tools and methods to ensure that the site is fast and always available, but these come at a cost.

When you make a change, expect it to take up to an hour to appear on the website. The website runs through a series of "builds," where all the content, profiles, and other data are assembled and put online. If your change was made after the last build, then it won't show up immediately. You can [always check the status of the website and builds here](https://beta.csumb.edu/status).

## Technical nitty-gritty

If you really want to know why the campus website works this way, follow me. The campus website is actually made up of lots of different sources of data:

* **Content** - Regular web content comes from our own content management system that our editors use to post information.
* **Profiles** - Profiles, directory search, and profile data in websites, are all stored in our campus identity system, Okta.
* **Courses** - Course catalog and schedule data comes from OASIS.
* **Others** - Several campus departments store data in Google Spreadsheets, Airtable bases, and other repositories.

All of that needs to be pulled together to build the site. To build the site, we use [Gatsby](https://gatsbyjs.org). Gatsby is a modern tool for building *static* web sites.

The campus website gets built by Gatsby, then pushed as a huge ball of HTML files into a static hosting environment. We chose to do this for several reasons:

* **Uptime** - Did you know that there is only one person on campus who can intervene if the website goes down? And this person likes to do many dangerous things? We want to make sure there's no web server or database needed to keep the website up.
* **Security** - Static website can't be hacked, since there's no app server running.
* **Speed** - Static websites are super fast!
