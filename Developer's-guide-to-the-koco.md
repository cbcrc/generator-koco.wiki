##### Installing the koco generator (Yeoman) & dependencies

See [generator-koco home page](https://github.com/cbcrc/generator-koco)

##### Before you start

Make sure that the project is up and running by typing this in the system console (terminal/command line tool) inside your koco project folder:

    gulp --open

This will open your app in a new browser window. Make sure there is no error in the browser console (Developer Tools).

 - [Creating your first page](https://github.com/cbcrc/generator-koco/wiki/Creating-your-first-page)



##### Associating a route to a page

A route is a relative URL (or a URL pattern - [here for more information](https://github.com/cbcrc/byroads.js)) that when matched will fire the navigation process for the page associated with it.

Type this line in the system console:

    yo koco:route

The generator will ask for:
- **What is the pattern of the route:** 

    `press enter to select default (root of the app - / )`

- **To which page is this route attached:** 

    `type home and press enter`

Note: *home* being the name of the page we created previously.

- **What's the default page title for this route:** The title will be part of the page configuration, and the value will be passed along to the "view model" if there is no title specified for the page.

    `type home and press enter`

This will register the home route associated with the home page in the "components.js" file.

Make sure that the page is accessible by typing this in the system console (terminal/command line tool) inside your koco project folder:

    gulp --open

A page with the title "Home" should appear.

##### Creating a first component

A component is any small part of your project: It can be a page, a dialogue, a utility JavaScript file or a small reusable UI part. It can contain html (view), JavaScript (view model, Knockout binding handler, utility library), images, styles (.less), etc. For this one, we will create a "special title" that will append "special" to a title passed as a parameter.

Type this line in the system console:

    yo koco:component special-title

*home* being the name of the page. By contention, this will create a folder "special-title" in the "components" folder of your koco project. Normally (except "html only" components), a component consists of a "view model" (JavaScript) file and a view (html) file. A component is nothing more than a KnockoutJS Component. See [KnockoutJS Components](http://knockoutjs.com/documentation/component-overview.html) for more information.

The generator will ask for:
- **Is the component html only:**  If the component has no specific behaviour other than displaying some data, you can choose to make it "html only". This will create only one file (html) instead of the normal 2 files (view model & view)

    `press enter to select default (No)`

This will also register the component in the "components.js" file.





##### Different kind of components (or maybe we should call this packages...)

- Component: this a resuable UI part, normally a view model and and view
- 