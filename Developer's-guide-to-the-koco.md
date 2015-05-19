##### Installing the koco generator (Yeoman) & dependencies

See [generator-koco home page](https://github.com/cbcrc/generator-koco)

##### Before you start

Make sure that the project is up and running by typing this in the system console (terminal/command line tool)

    gulp --open

This will open your app in a new browser window. Make sure there is no error in the browser console (Developer Tools).

##### Creating your first page

Type this in the system console:

    yo koco:page home

home is the name of the page. A koco page is similar to a controller in the MVC world. It's the name of the "view model" that can be use to handler one or more routes (url patterns). A page is not a route. To use this page we will have to add a route and tell it to use this page as "view model".

The generator will ask for:
- Is the page html only: Normally, a page consists of a "view model" (JavaScript file) and a view (html file) but, if the page has no specific behaviour other than displaying some data, you can choose to make it "html only".
- Do you need an activator for this page: An activator is a module (JavaScript file) responsible to do some stuff before a page is rendered. It can, by example, call an API endpoint and tell the router if 

