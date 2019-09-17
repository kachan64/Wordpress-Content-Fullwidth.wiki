### What is this?
This let's you specify fullwidth or pretty much any classes to your body class.

If a template forces you to use sidebar and you decided to ditch the sidebar for particular page, post, category etc this is something you want.

### Can there be a conflict with my theme?
Yes, if your theme's customization has the option to turn on/off sidebars or even post/page settings. That's why is recommended to use this trick where you really want to turn off sidebars.

### How to use?
Pop this anywhere inside your theme's functions.php. Just make sure is before any closing brackets or else may render your site broken.

Change `is_page('home')` to anything you want. Those are good examples of conditional tags from Wordpress Codex:
[Conditional Tags](https://codex.wordpress.org/Conditional_Tags)

You will need to find how your theme constructs fullwidth `rightsidebar fullwidth-layout no-slider` is one example from a theme which triggers fullwidth.

Make sure the code for calling sidebar/s are also removed.
