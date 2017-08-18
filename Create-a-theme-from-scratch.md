Create a new directory with the desired name in ~/FlatSiteBuilder/themes/.  
Inside of this newly created directory create the other necessary directory as follows.  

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
`{% include head.html %}`  
`<body>`  

## Navigation
Each page can be associated with a specific menu.  
Here is a sample to implement the navigation part.  

`<ul class="nav nav-pills nav-main scroll-menu" id="topMain">`  
`{% for item in site.menus[page.menu] %}`  
`    <li {% if item.url == page.url %}class="active"{% endif %}>`  
`        <a href="{{ item.url }}">{{ item.title }}</a>`  
`    </li>`  
`{% endfor %}`  
`</ul>`  

## Varibales
There are some variables you can use in the theme.  
- `site.menus` an array of menus
- `site.pages` an array of pages
- `site.posts` an array of posts
- `site.title` the title of the site
- `site.description` a description for the site
- `site.theme` the theme for the site
- `site.theme_accent` a themes accent color
- `site.copyright` the copyright message

- `page.author` the author of the page
- `page.date` the date the page was created
- `page.excerpt` the short text for a post
- `page.layout` the layout of the page
- `page.logo` the path of the logo for this page
- `page.menu` the name of the menu for this page
- `page.title` the title for the page
- `page.url` the webaddress for the page 

Wasn't that easy?
