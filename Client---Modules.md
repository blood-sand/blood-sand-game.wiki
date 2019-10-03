## Abstract
Modules were put in the browser to give developers a way to encapsulate code and share data more safely. Using modules allows developers to separate concerns, share data, and keep files small. Modules don't restrict you completely, and allow you to get work done. Because of the nature of JavaScript in the browser, developers still need to be smart about not polluting global. Thankfully, Modules provide a means of sharing data so that it's easy to get work done without performing bad practices that end up hindering development speed in the long run.

Modules are very fast. They get compiled into a single JavaScript file- the CSS, HTML, and JavaScript from all of the modules are all built and compressed together. 

Modules have advantages of structured programming (such as speed or quick little scripts with little boiler plate), advantages of Object Oriented Programming (loosely coupled, clear design), and of course JavaScript gives us exceptional Functional Programming advantages like first-class functions, event listeners, proxy objects, and so much more.

## What Modules Do
* **Separate concerns** 
* * by storing HTML, CSS, and JavaScript files that associate with each other together.
* * by enforcing a single sub-directory is used, modules encourage the developer to keep each concern small.
* * by offering a hierarchical design and encouraging the use of multiple files, refactoring large modules into smaller ones is much easier.
* **Share data** within the module.
* * JavaScript files are stored as constructor functions that share a prototype. This allows them to share state with other scripts within the same module. Modules use `this` and provide a `state` object among other things to make sharing within a module easy.
* * * The `state` member is a special sort of object, allowing the scripts to listen for changes on `state` and bind event listeners to react to data changes. This allows the developer to separate the concern of the user experience from talking with the server, and various other situations. 
* * HTML Files are automatically parsed by jQuery, ready to select, add style to, and use in clever ways.
* * CSS Files are stored within the module as text. 
* * * Generally, you wrap `<style>` tags around your css, and append it to `<head>` in order to use it. You would do this using JavaScript.
* * * You may reference the main CSS files if you like, or name-space your CSS using a single ID so that you don't mess anything up. 
* * * Given the nature of CSS, it's possible to use CSS outside of your module. That's a bad idea, because finding and changing that code is much more difficult. It's best to keep CSS for a module namespaced.
* **Share data** with other modules.
* * JavaScript files have a `share` member, similar to the `state` member mentioned above. Unlike `state`, the `share` object is exposed to sibling modules.
* * Modules may have child modules. When you fetch a module (using `this.fetch()` for children or `modules.fetch()` for top-level modules) you can access all members of the module's prototype. For example, you can access `state`, `share`, any HTML file, or anything explicitly exposed.

