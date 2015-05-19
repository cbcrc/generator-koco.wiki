##### Installing the koco generator (Yeoman) & dependencies

See [generator-koco home page](https://github.com/cbcrc/generator-koco)

##### Before you start

Make sure that the project is up and running by typing this in the system console (terminal/command line tool)

    gulp --open

This will open your app in a new browser window. Make sure there is no error in the browser console (Developer Tools).

##### Creating your first page

Type this line in the system console:

    yo koco:page home

*home* being the name of the page. By contention, this will create a folder "home-page" in the "components" folder of your koco project. Normally (except "html only" pages), a page consists of a "view model" (JavaScript) file and a view (html) file. A koco page is nothing more than a KnockoutJS Component. See [KnockoutJS Components](http://knockoutjs.com/documentation/component-overview.html) for more information.

Important: A page is not a route. To use this page you will have to add a route and associate the route to this page (we will do that next).

The generator will ask for:
- **Is the page html only:** Normally, a page consists of a "view model" (JavaScript file) and a view (html file) but, if the page has no specific behaviour other than displaying some data, you can choose to make it "html only".

    press enter to select default (No)

- **Do you need an activator for this page:** An activator is a module (JavaScript file) responsible to do some stuff (it can be asynchronous) before a page is rendered, including telling the router if the URL exists or not. It can, by example, call an API for a specific content based on a URL parameter.

    press enter to select default (No)
