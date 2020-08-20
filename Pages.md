This is where (except for index.html) all our html files are located.

**ORGANIZATIONAL FORMAT:**

Since the website url will look exactly like our folder directory, we don't want too many nested folders
in folders (even though that would look nice)

Generally, each folder here (applications, subjects, partners) all correspond to an item on our home nav bar.

For items that are dynamically loaded in (headers, footers, sidebars, etc.), They are put as a standalone file
in the same directory as all the files that it will influence/be loaded into.

Ex: header.html is directly under folder 'pages' because it will be loaded into every page on our website.
Ex2: pages/subjects/subjects_sidebar.html is located under the 'subjects' folder because it affects every
     page in that folder.

