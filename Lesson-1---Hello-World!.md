[[⬅️  to Course Overview|Course Overview]] || [📝 Lesson 1 Feedback](https://github.com/BuddyLReno/rails-stimulus-intro/issues/new?labels=feedback%2C+lesson%201) || [🐞 Lesson 1 Bug Report](https://github.com/BuddyLReno/rails-stimulus-intro/issues/new?labels=bug%2C+lesson%201)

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

## ✅ Create your first controller

Relevant Docs: [Controllers](https://stimulusjs.org/reference/controllers) | [Actions](https://stimulusjs.org/reference/actions)

**Tasks**
* Create a file called `hello_world_controller.js` in `app/frontend/controllers`
* Add initial HelloWorldController class.
* Connect the HelloWorldController to the `<div>` wrapper.
* Add a target to run a function when the button is clicked.
* Use the function to insert a message in the textbox.

In `/app/frontend/controllers` create a new file called `hello_world_controller.js`.

Paste in the following code:

```javascript
import { Controller } from "stimulus"

export default class HelloWorldController extends Controller {
  // CODE ME
}
```

> 💡 _You should already be familiar with some of this syntax, but if you aren't, here's the relevant docs for your perusal:_
> * [Import | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import)
> * [Classes | MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
> * [Export | MDN](https://developer.mozilla.org/en-US/docs/web/javascript/reference/statements/export)
> * [ES6 import, export, default cheatsheet | HackerNoon](https://hackernoon.com/import-export-default-require-commandjs-javascript-nodejs-es6-vs-cheatsheet-different-tutorial-example-5a321738b50f)

Since there's no code in the controller yet, nothing will happen when you visit the page or click the button. Let's change that.