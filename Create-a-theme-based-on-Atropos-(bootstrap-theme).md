# Creating a theme for the FlatSiteBuilder
As base we have got the Atropos theme which you can buy here:
https://wrapbootstrap.com/user/stepofweb  
This wiki is an addition the this video: https://youtu.be/azD13Ie88aY

But you might also use any html website as a base for a theme.

Atropos is delivered with a sample website with the name index.html which you will find in the HTML folder.

We create a new folder with the name "atropos" under ~/FlatSiteBuilder/themes
In this folder we create a folder named "layouts" and copy the index.html to the newly created folder.
Then we are renaming this file to "default.html".
We are also creating a folder named "includes" where we will store some parts of the website as html files.
Also the folder "assets" will be created under .../themes/atropos.
We then copy all files and folders from the assets folder of the theme sources to this assets folder.

Now we open the default.html and look for the following part.  
`	<!-- WRAPPER -->`
		`<div id="wrapper"> `
		`...`
		`</div>`
	`<!-- /WRAPPER -->`
We delete all the html code in between these tags.

We are changing this part to  
`	<!-- WRAPPER -->`
	`<div id="wrapper">`
		
	`{{ content }}`
	
	`</div>`
	`<!-- /WRAPPER -->`
That means we are replacing the whole content with the variable {{ content }}.
This var will be filled with the html created by the FlatSiteBuilder in the generation process.

We are also removing unneeded content like the following.
`	<!-- styleswitcher - demo only -->`
	`<link href="assets/css/color_scheme/orange.css" rel="alternate stylesheet" type="text/css" title="orange" />`
	`...	`
	`<!-- /styleswitcher - demo only -->`
		
		
	`<!-- STYLESWITCHER - REMOVE ON PRODUCTION/DEVELOPMENT -->`
	`<link href="assets/plugins/styleswitcher/styleswitcher.css" rel="stylesheet" type="text/css" />		`

	`<!-- STYLESWITCHER - REMOVE ON PRODUCTION/DEVELOPMENT -->`
	`...`
	`<!-- /STYLESWITCHER -->`

The rest of the code is up to you...if you want to keep part or if you want to drop some parts.

Now you have got a working theme which you are able to test right now.

## Next steps...
If you want to clean up your theme files you can do the following.
Just copy parts of the html and put them into separate html files which you store in the includes folder.
My default.html looks like this after cleaning up.

`	<!DOCTYPE html>`
	`<!--[if IE 8]>			<html class="ie ie8"> <![endif]-->`
	`<!--[if IE 9]>			<html class="ie ie9"> <![endif]-->`
	`<!--[if gt IE 9]><!-->	<html> <!--<![endif]-->`
	`<head>`
		`{% include head.html %}`
	`</head>`
	`<body>`
		`{% include topnav.html %} `
	
		`{% include page.html %}`

		`{% include footer.html %}`

		`{% include script.html %}`

	`</body>`
	`</html>`

To include a html part you can use the following syntax:
	`{% include <filename.html> %}`
 
## Menu
Here is a sample for the menu part which is a bit tricky if you try to create it for the first time.

`	<!-- Top Nav -->`
	`<div class="navbar-collapse nav-main-collapse collapse pull-right">`
	`<nav class="nav-main mega-menu">`
		`<ul class="nav nav-pills nav-main scroll-menu" id="topMain">`
			`{% for item in site.menus[page.menu] %}`
			`{% if item.hasItems == "true" %}`
			`<li class="dropdown">`
				`<a class="dropdown-toggle" href="#">`
					`<img src="{{ item.icon }}" width="16" height="11" alt="{{ item.title }}" /> {{ item.title }} <i class="fa fa-angle-down"></i>`
				`</a>`
				`<ul class="dropdown-menu">`
					`{% for subitem in item.items %}`
					`<li>`
						`<a href="{{ subitem.url }}"><img src="{{ subitem.icon }}" width="16" height="11" alt="{{ subitem.title }}" /> {{ subitem.title }}</a>`
					`</li>`
					`{% endfor %}`
				`</ul>`
			`</li>`
			`{% else %}`
			`<li{% if item.url == page.url %} class="active"{% endif %}>`
				`<a {{ item.attributes }} href="{{ item.url }}">{% if item.icon != "" %}<img src="{{ item.icon }}" width="16" height="11"/>{% endif %}{{ item.title }}</a>`
			`</li>`
			`{% endif %}`
			`{% endfor %}`
		`</ul>`
	`</nav>`
	`</div>`
	`<!-- Top Nav end -->`

Here we have got some Django like syntax.
Like ...  
`	{% for item in site.menus[page.menu] %}`
		`<a {{ item.attributes }} href="{{ item.url }}">`
	`{% endfor %}`

The page.menu is stored in the <page>.xml source file which you will find under ~/FlatSiteBuilder/sources/<projectname>/pages/<page>.html  
	`<Content title="AnimationMaker" menu="default" ...`

The site.menus is a has table where all menus for this site are listet.
So you are able to create one or more menus for every page or post which makes it very flexable.

## Footer
The html for the footer has also been separated into the include file footer.html which makes it easy to be reused for multilingual websites.

`	<!-- FOOTER -->`
	`<footer>`
	`<!-- copyright , scrollTo Top -->`
	`<div class="footer-bar">`
		`<div class="container">`
			`<span class="copyright">{{ site.copyright }}</span>`
			`<a class="toTop" href="#topNav">TO TOP <i class="fa fa-arrow-circle-up"></i></a>`
		`</div>`
	`</div>`
	`<!-- copyright , scrollTo Top -->`


	`<!-- footer content -->`
	`<div class="footer-content">`
		`<div class="container">`

			`<div class="row">`

				`{% include footercontent.html %}`
					
			`</div>`

		`</div>`
	`</div>`
	`<!-- footer content -->`

	`</footer>`
	`<!-- /FOOTER -->`

As you can see the footercontent.html will be included separetely.
In this case the footercontent.html is empty and can be overridden by the webiste.
This means if the website project has got this file also in the include folder than the file from the website will be taken to render the pages.
So the content creator is able to put his content footer content there.


## Head
The file head.html contains all the meta data, stylesheets etc...

`	<meta charset="utf-8" />`
	`<title>{{ page.title }}</title>`
	`<meta name="keywords" content="HTML5,CSS3,Template" />`
	`<meta name="description" content="" />`
	`<meta name="Author" content="{{ page.author }}" />`

	`<!-- mobile settings -->`
	`<meta name="viewport" content="width=device-width, maximum-scale=1, initial-scale=1, user-scalable=0" />`

	`<!-- WEB FONTS -->`
	`<link href="https://fonts.googleapis.com/css?family=Open+Sans:300,400,700,800" rel="stylesheet" type="text/css" />`

	`<!-- CORE CSS -->`
	`<link href="assets/plugins/bootstrap/css/bootstrap.min.css" rel="stylesheet" type="text/css" />`
	`<link href="assets/css/font-awesome.css" rel="stylesheet" type="text/css" />`
	`<link href="assets/plugins/owl-carousel/owl.carousel.css" rel="stylesheet" type="text/css" />`
	`<link href="assets/plugins/owl-carousel/owl.theme.css" rel="stylesheet" type="text/css" />`
	`<link href="assets/plugins/owl-carousel/owl.transitions.css" rel="stylesheet" type="text/css" />`
	`<link href="assets/plugins/magnific-popup/magnific-popup.css" rel="stylesheet" type="text/css" />`
	`<link href="assets/css/animate.css" rel="stylesheet" type="text/css" />`
	`<link href="assets/css/superslides.css" rel="stylesheet" type="text/css" />`

	`<!-- REVOLUTION SLIDER -->`
	`<link href="assets/plugins/revolution-slider/css/settings.css" rel="stylesheet" type="text/css" />`

	`<!-- BLOG CSS -->`
	`<link href="assets/css/blog.css" rel="stylesheet" type="text/css" />`

	`<!-- THEME CSS -->`
	`<link href="assets/css/essentials.css" rel="stylesheet" type="text/css" />`
	`<link href="assets/css/layout.css" rel="stylesheet" type="text/css" />`
	`<link href="assets/css/layout-responsive.css" rel="stylesheet" type="text/css" />`
	`<link href="assets/css/color_scheme/{{ theme.accentcolor }}.css" rel="stylesheet" type="text/css" />`
	`{% if theme.darkness == "dark" %}<link id="css_dark_skin" href="assets/css/layout-dark.css" rel="stylesheet" type="text/css" />{% endif %}`

	`<!-- YOUR STYLE HERE -->`
	`<link href="assets/css/style.css" rel="stylesheet" type="text/css" />`

	`<!-- Morenizr -->`
	`<script type="text/javascript" src="assets/plugins/modernizr.min.js"></script>`

	`{% if site.useFbPixelCode == "true" %}`
	`{% include facebook-pixelcode.html %}`
	`{% endif %}`

	`{{ plugin.styles }}`


Here we use some variables like page.author or site.author, theme.accentcolor, theme.darkness, site.useFbPixelCode and plugin.styles.
Where the author can be set for the whole site and/or individually for each page/post.
The theme vars will be set in a specific theme xml file which will be written and readed by a specific theme plugin for the theme.

AtroposTheme.xml
	`<?xml version="1.0" encoding="UTF-8"?>`
	`<Settings accentcolor="orange" darkness="light"/>`

So if you don't want to build a theme plugin you may also use additional site variables.
Like this:
	`<Site theme="atropos" themeDarkness="light" themeAccentColor="blue" ...`

and then you can use these variables inside the html like this:
	`<link href="assets/css/color_scheme/{{ site.themeAccentColor }}.css" rel="stylesheet" type="text/css" />`
	`{% if site.themeDarkness == "dark" %}<link id="css_dark_skin" href="assets/css/layout-dark.css" rel="stylesheet" type="text/css" />{% endif %}`

The site vars like the site.useFbPixelCode can be set directly in the site.xml file.
	`<Site theme="atropos" useFbPixelCode="true" ...`

The var plugin.styles is a placeholder where all itemplugins may render its stylesheets like the slider plugin renders this for example:
	`<link href="assets/plugins/revolution-slider/css/settings.css" rel="stylesheet" type="text/css"/>`


## TopNav
This code makes it possible to use a different logo for each page.
This might be enhanced so that a page logo will be used if no logo has been specified for the page.
Maybe later...

`	<!-- TOP NAV -->`
	`<header id="topNav"><!-- remove class="topHead" if no topHead used! -->`
	`<div class="container">`

	`<!-- Mobile Menu Button -->`
	`<button class="btn btn-mobile" data-toggle="collapse" data-target=".nav-main-collapse">`
		`<i class="fa fa-bars"></i>`
	`</button>`

	`<!-- Logo text or image -->`
	`<a class="logo" href="#wrapper">`
		`<img src="assets/images/{{ page.logo }}" alt="{{ site.title }}" />`
	`</a>`

	`{% include nav.html %}`
	

	`</div>`
	`</header>`

	`<span id="header_shadow"></span>`
	`<!-- /TOP NAV -->`

The nav.html which I have mentioned before will be included here also.

## Script
The file script.html contains the following:

`	<!-- JAVASCRIPT FILES -->`
	`<script type="text/javascript" src="assets/plugins/jquery-2.0.3.min.js"></script>`
	`<script type="text/javascript" src="assets/plugins/jquery.easing.1.3.js"></script>`
	`<script type="text/javascript" src="assets/plugins/jquery.cookie.js"></script>`
	`<script type="text/javascript" src="assets/plugins/jquery.appear.js"></script>`
	`<script type="text/javascript" src="assets/plugins/jquery.isotope.js"></script>`
	`<script type="text/javascript" src="assets/plugins/masonry.js"></script>`

	`<script type="text/javascript" src="assets/plugins/bootstrap/js/bootstrap.min.js"></script>`
	`<script type="text/javascript" src="assets/plugins/magnific-popup/jquery.magnific-popup.min.js"></script>`
	`<script type="text/javascript" src="assets/plugins/owl-carousel/owl.carousel.min.js"></script>`
	`<script type="text/javascript" src="assets/plugins/stellar/jquery.stellar.min.js"></script>`
	`<script type="text/javascript" src="assets/plugins/knob/js/jquery.knob.js"></script>`
	`<script type="text/javascript" src="assets/plugins/jquery.backstretch.min.js"></script>`
	`<script type="text/javascript" src="assets/plugins/superslides/dist/jquery.superslides.min.js"></script>`
	`<script type="text/javascript" src="assets/plugins/mediaelement/build/mediaelement-and-player.min.js"></script>`

	`<script type="text/javascript" src="assets/js/scripts.js"></script>`

	`{% include analytics.html %}`
	`{{ plugin.scripts }}`

Here we include a analytics.html which may include google anylytics script or the like.
The var plugin.scripts is a placeholder for all item plugins to render its script references like the slider plugin renders the following for example:

	`<script type="text/javascript" src="assets/plugins/revolution-slider/js/jquery.themepunch.plugins.min.js"></script>`
	`<script type="text/javascript" src="assets/plugins/revolution-slider/js/jquery.themepunch.revolution.min.js"></script>`
	`<script type="text/javascript" src="assets/plugins/revolution-slider/js/slider_revolution.js"></script>`
 
## Conclusion
You can see that its very easy to build a theme for the FlatSiteBuilder.
If you want to see the whole theme code you can have a look at the github repo for the FlatSiteBuilder stored in the folder /web.

If you need help please don't hesitate to contact me.
I would really appreciate to see your themes. 
Maybe we could create a website together where users may donwload all your themes.
The easiest way would be to create a github repository where we can upload the themes.

