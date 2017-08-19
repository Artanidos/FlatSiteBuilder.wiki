Create a new directory with the desired name in ~/FlatSiteBuilder/themes/.  
Inside of this newly created directory create the other necessary directory as follows.  

  - assets
    - css
    - images
    - fonts
    - js
  - includes
  - layouts

Copy all your needed assets into the specific directories.  

Create a file called default.html inside the layouts folder.  
This file may hold all necessary html for the web side.  
At the desired place put a `{{ page.content }}` tag. This will be the place where the content takes place.  

## Parts
If you want yoo can separate the html into parts.  
Therefore create the part html files into the includes folder and insert these parts into the default.html files as follows.  

`<html>`  
`{% include head.html %}`  
`<body>`  

## Navigation
Each page can be associated with a specific menu.  
Here is a sample to implement the navigation part.  

`<ul class="nav nav-pills nav-main" id="topMain">`  
`{% for item in site.menus[page.menu] %}`  
`    <li {% if item.url == page.url %}class="active"{% endif %}>`  
`        <a href="{{ item.url }}">{{ item.title }}</a>`  
`    </li>`  
`{% endfor %}`  
`</ul>`  

## Navigation for single page web sites
`<ul class="nav nav-pills nav-main scroll-menu" id="topMain">`  
`{% for item in site.menus[page.menu] %}`  
`<li><a class="scrollTo" href="{{ item.url }}">{{ item.title }}</a></li>`  
`{% endfor %}`  
`</ul>`  

Where menu in the Site.xml looks like this...  
`<Menu name="index">`  
  `<Item url="#wrapper" title="Home"/>`  
  `<Item url="#topic" title="Topic"/>`  
  `...`  

And the html looks like this..  
`<div id="topic">`  

## SEO
If page keywords are not set then site keywords will be used.  
`<meta name="keywords" content="{% if page.keywords == "" %}{{ site.keywords }}{% else %}{{ page.keywords }}{% endif %}" />`  

## Varibales
There are some vaiables you can use in the theme.  
- `site.menus` An array of menus. To be used with `page.menu` in the navigation part.
- `site.pages` An array of pages.
- `site.posts` An array of posts.
- `site.title` The title of the site.
- `site.description` A description for the site.
- `site.theme` The theme for the site.
- `site.theme_accent` A themes accent color.
- `site.copyright` The copyright message.  
- `site.keywords` A list of keywords to be used for SEO.  

- `page.author` The author of the page.
- `page.date` The date the page was created.
- `page.excerpt` The short text for a post.
- `page.layout` The layout of the page.
- `page.logo` The path of the logo for this page. So each page may have an own logo.
- `page.menu` The name of the menu for this page. To be used with `site.menus[page.menu]` in the navigation part.
- `page.title` The title for the page.
- `page.url` The web address for the page.  
- `page.keywords` A list of keywords to be used for SEO. (They will override site.keywords)  

