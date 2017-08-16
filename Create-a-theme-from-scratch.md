# Lets create a new theme from scratch

Create a new directory with the desired name in ~/FlatSiteBuilder/themes/.
Inside of this newly created directory create the other necessary directory as follows.
themename
  - assets
    - css
    - images
    - js
  - includes
  - layouts

Copy all your needed assets into the specific directories.

Create a file called default.html inside the layouts folder.
This file may hold all necessary html for the web side.
At the desired place put a `{{ content }}` tag. This will be the place where the content takes place.

## Parts
If you want yoo can separate the html into parts.
Therefore create the part html files into the includes folder and insert these parts into the default.html files as follows.

`<html>`
`{% include "head.html" %}`
`<body>`

Wasn't that easy?
