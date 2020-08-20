The js folder contains all the javascript files for the website.

There are two naked files not in folders:
common.js - The config file used by the library RequireJS that is used in this project to organize code and
            import statements

google_analytics.js: It is what it is called: runs Google analytics stuff.

They are divided into 3 folders:
   * app
       * *This folder contains our custom code for each page. It is further divided into 2 more folders:
           * *page_functionality
             * * *This is for anything that makes the page work.
               * * *This includes adding in elements (such as the header and footer),
                  or creating cookies, or loading json/csv files

           * * ui_animations
               * * * This is for any stylistic javascript that cannot be done in css
                * * * This includes auto scrolling, hover animations, etc.

   * libs
        * * Fairly straightforward - contains our js libraries that we reference in other places.

   * pages
        * * This is the 'train station' javascript file: it does the importing, content loading, and runs the
          js code found in other files
        * * In each html file, there will only be ONE script tag (excluding fonts and other random things):
          That ONE script tag will refer to a file found in the pages folder.
        * * They will be named "page_" + The page that they are created for
       * * EX: page_index.js will run various js files required to make the index.html page function the way
              it looks
        * * Once again, if multiple pages all use a similar code, group them as one file (ex: page_highschool_uni.js)