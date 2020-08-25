[[⬅️  to Lesson 1 Details|Lesson-1---Hello-World!]] || [📝 Lesson 1 Feedback](https://github.com/BuddyLReno/rails-stimulus-intro/issues/new?labels=feedback%2C+lesson%201) || [🐞 Lesson 1 Bug Report](https://github.com/BuddyLReno/rails-stimulus-intro/issues/new?labels=bug%2C+lesson%201)

## Dynamic Loader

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

## Create the controller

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