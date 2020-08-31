[[⬅️  to Course Overview|Course Overview]] || [📝 Lesson 1 Feedback](https://github.com/BuddyLReno/rails-stimulus-intro/issues/new?assignees=&labels=feedback%2C+lesson+1&template=---lesson-1-feedback.md&title=) || [🐞 Lesson 1 Bug Report](https://github.com/BuddyLReno/rails-stimulus-intro/issues/new?assignees=&labels=bug%2C+lesson+1&template=---lesson-1-bug-report.md&title=)

In this lesson, you'll be installing Stimulus, setting up the dynamic loading with webpacker in `application.js`, and creating your first controller. The following is a checklist of tasks with relevant documentation to help you complete this lesson.

## ✅ Start the App
In your terminal, run `bundle && yarn` to get your dependencies installed. Run `bundle exec rails s` and navigate in your browser to [http://localhost:3000](http://localhost:3000)

![Hello World Page](https://i.imgur.com/O2dIRy1.png)

We'll be building a controller that will hook into the button and insert "Hello world!" into the textbox. First things first, install stimulus.

## ✅ Add stimulus with Yarn.

`yarn add stimulus`

## ✅ Setup the dynamic loader in application.js

Relevant Docs: [Stimulus Docs - Installation Using Webpack](https://stimulusjs.org/handbook/installing#using-webpack)

**Tasks**
* Setup dynamic loader

### Walkthrough

Since rails is using webpack by default for javascript, stimulus utilizes a dynamic loader which means you don't have to manually load each controller into Stimulus' application instance. 

```javascript
// other systems
import { Application } from "stimulus"

import HelloController from "./controllers/hello_controller"
import ClipboardController from "./controllers/clipboard_controller"

const application = Application.start()
application.register("hello", HelloController)
application.register("clipboard", ClipboardController)

// with webpack
import { Application } from "stimulus"
import { definitionsFromContext } from "stimulus/webpack-helpers"

const application = Application.start()
const context = require.context("./controllers", true, /\.js$/)
application.load(definitionsFromContext(context))
```
Add the webpack code to `application.js` located in `/app/frontend/packs`

With this setup, you need to add all your `*_controller.js` files in `/app/frontend/controllers`. This dynamic loader will look in that folder and all subfolders for controller files to dynamically load. instead of needing to manually specify each controller like the example above.


## ✅ Create your first controller

Relevant Docs: [Controllers](https://stimulusjs.org/reference/controllers) | [Actions](https://stimulusjs.org/reference/actions) | [Controller Naming Conventions](https://stimulusjs.org/reference/controllers#naming-conventions) | [Controller Scope](https://stimulusjs.org/reference/controllers#scopes)

**Tasks**
* Create a file called `hello_world_controller.js` in `app/frontend/controllers`
* Add initial HelloWorldController class.
* Connect the HelloWorldController to the `<div>` wrapper.

### Walkthrough
In `/app/frontend/controllers` create a new file called `hello_world_controller.js`. 

Paste in the following code:

```javascript
import { Controller } from "stimulus"

export default class HelloWorldController extends Controller {
  // CODE ME
}
```

This setups a class called HelloWorldController that stimulus will load. If you wish, you are also able to leave the class name off and allow the `import` in other files to name your controller, but I prefer to explicitly name them. 

> 💡 _You should already be familiar with some of this syntax, but if you aren't, here's the relevant docs for your perusal:_
> * [Import | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import)
> * [Classes | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
> * [Export | MDN](https://developer.mozilla.org/en-US/docs/web/javascript/reference/statements/export)
> * [ES6 import, export, default cheatsheet | HackerNoon](https://hackernoon.com/import-export-default-require-commandjs-javascript-nodejs-es6-vs-cheatsheet-different-tutorial-example-5a321738b50f)

So we have the controller, and the Stimulus application will load it, but we have to make this controller aware of the html. We do that by attaching a special data attribute to an html element that will tell Stimulus to attach a controller to that element. To get to the html we want to attach to, open `/app/views/home/index.html.erb`. You'll find the html for our very simple homepage here. 

On the `<div>` element, modify it to read: `<div data-controller="hello-world">`. 

```html
<h1>Hello World</h1>

<div data-controller="hello-world">
  <button>Say Hello!</button>
  <input type="text"/>
</div>
```

Stimulus' [naming convention](https://stimulusjs.org/reference/controllers#naming-conventions) specifies that controller names are written in kebab-case (ex: date-picker, list-item, hello-world). The word `controller` is dropped off the name of the class identifier. Now your new `HelloWorldController` is aware of your html and is finally attached! 

**📌 A little note about Scope**

When you attach a controller to an element via `data-controller`, you are defining the scope of what html your controller can be aware of. In our current setup, the button and input elements are part of the `HelloWorldController` scope, but the `<h1>` tag is not part of that scope. If you try to attach stimulus event handlers and targets, they will not be picked up by the `HelloWorldController`.

## ✅ Make a button action