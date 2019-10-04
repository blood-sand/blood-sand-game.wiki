## Abstract
Modules were put in the browser to give developers a way to encapsulate code and share data more safely. Using modules allows developers to separate concerns, share data, and keep files small. Modules don't restrict you completely, and allow you to get work done. Because of the nature of JavaScript in the browser, developers still need to be smart about not polluting global. Thankfully, Modules provide a means of sharing data so that it's easy to get work done without performing bad practices that end up hindering development speed in the long run.

Modules are very fast. They get compiled into a single JavaScript file- the CSS, HTML, and JavaScript from all of the modules are all built and compressed together. This should lead to a smoother transition to a solid offline experience when the time comes to make that switch. For the current state of the project, this allows us to handle all of the navigation in the browser. Load times are ridiculously fast after cache, and faster than most web-sites before cache. In the future, modules may be optimized further to reduce the first-time-visitor load times by deferring modules that aren't needed right away. With modern web browsers, it's possible to build our own caching system, so modules are simply the best way to go all around. (Correct me if I'm wrong.)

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
* * * Make your CSS a templated language. We're using JavaScript here, so why not preprocess it? I don't personally do this right now, but the advantages of using identifiers to store colors is clear. It's even possible to use SCSS, SASS, or anything else in the future. We can parse this using Node.JS on the server or JavaScript in the browser.
* * * You may reference the main CSS files if you like, or name-space your CSS using a single ID so that you don't mess anything up. I do a little bit of both. I reference jQuery-ui styles, the main.css styles, and, when needed, module-specific styles. It seems to be easy to work this way.
* * * Given the nature of CSS, it's possible to use CSS defined within module outside of your module- or even in other modules.. That's a bad idea, because finding and changing that code is much more difficult. It's best to keep CSS for a module namespaced.
* **Share data** with other modules.
* * JavaScript files have a `share` member, similar to the `state` member mentioned above. Unlike `state`, the `share` object is exposed to sibling modules.
* * Modules may have child modules. When you fetch a module (using `this.fetch()` for children or `modules.fetch()` for top-level modules) you can access all members of the module's prototype. For example, you can access `state`, `share`, any HTML file, or anything explicitly exposed.

