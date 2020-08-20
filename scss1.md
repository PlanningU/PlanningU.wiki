This is the scss (SASS) folder.

Why don't we use CSS? Well, SASS has some special properties that allow for content to be more dynamically typed.

It is basically CSS with some cool features.

FORMATTING:

The master file is called styles.scss
In styles.scss, ONLY have code that affects the ENTIRE website
 *  ex: for #main-info, this is our wrapper that affects the entire website. Therefore, styling should be done
       in the styles.scss folder.

Each .scss file has a name that refers to what it styles.
When naming, make sure to put an _ (underscore) in front of the title. This is how the master file (styles.scss) will find it.
Ex: _header_footer.scss contains styling that affects the header and footer (header.html, footer.html)

You do NOT need to have a new scss file for each webpage. If you have an element that is used across multiple
pages, have the styling in a file that describes every page.
Ex: _uni_highschool.scss has styling that affects all the university and highschool pages. Since they all have a similar design,
    the styling can be put under one file.

