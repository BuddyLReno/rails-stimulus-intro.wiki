[[⬅️  to Course Overview|Course Overview]] || [📝 Lesson 1 Feedback](https://github.com/BuddyLReno/rails-stimulus-intro/issues/new?assignees=&labels=feedback%2C+lesson+1&template=---lesson-1-feedback.md&title=) || [🐞 Lesson 1 Bug Report](https://github.com/BuddyLReno/rails-stimulus-intro/issues/new?assignees=&labels=bug%2C+lesson+1&template=---lesson-1-bug-report.md&title=)

In this lesson, you'll be installing Stimulus, setting up the dynamic loading with webpacker in `application.js`, and creating your first controller. The following is a checklist of tasks with relevant documentation to help you complete this lesson.

## ✅ Start the App
In your terminal, navigate to the `starter-app` folder and run `bundle && yarn` to get your dependencies installed. Run `bundle exec rails s` and navigate in your browser to [http://localhost:3000](http://localhost:3000)

![Hello World Page](https://i.imgur.com/O2dIRy1.png)

We'll be building a controller that will hook into the button and insert "Hello world!" into the textbox. First things first, install stimulus.

## ✅ Add stimulus with Yarn.

`yarn add stimulus`

## ✅ Setup the dynamic loader in application.js

Relevant Docs: [Stimulus Docs - Installation Using Webpack](https://stimulusjs.org/handbook/installing#using-webpack)

### Walkthrough

Since rails is using webpack by default for javascript, stimulus utilizes a dynamic loader which means you don't have to manually load each controller into Stimulus' application instance. 

Add the following code to `application.js` located in `/app/frontend/packs`

```javascript
// with webpack
import { Application } from "stimulus"
import { definitionsFromContext } from "stimulus/webpack-helpers"

const application = Application.start()
const context = require.context("../controllers", true, /\.js$/)
application.load(definitionsFromContext(context))
```

With this setup, you need to add all your `*_controller.js` files in `/app/frontend/controllers`. This dynamic loader will look in that folder and all subfolders for controller files to dynamically load. instead of needing to manually specify each controller like the example above.


## ✅ Create your first controller

Relevant Docs: [Controllers](https://stimulusjs.org/reference/controllers) | [Controller Naming Conventions](https://stimulusjs.org/reference/controllers#naming-conventions) | [Controller Scope](https://stimulusjs.org/reference/controllers#scopes)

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

When you attach a controller to an element via `data-controller`, you are defining the scope of what html your controller can be aware of. In our current setup, the button and input elements are part of the `HelloWorldController` scope, but the `<h1>` tag is not part of that scope. If you try to attach stimulus event handlers and targets to the `h1` tag, they will not be picked up by the `HelloWorldController`.

## ✅ Make a button action
Relevant docs: [Actions](https://stimulusjs.org/reference/actions) | [Action Descriptors](https://stimulusjs.org/reference/actions#descriptors) | [Action Naming Conventions](https://stimulusjs.org/reference/actions#naming-conventions)

**Tasks**
* Add a function called `sayHello` to the controller.
* Function prints "Hello World!" to the textbox.
* Activate function with a click event on the button.

### Walkthrough

Now that you have a controller, let's try using it. In the controller, create a function called sayHello and add a console log to it. Functions are named using [camelCase](https://stimulusjs.org/reference/actions#naming-conventions). 

```javascript
export default class HelloWorldController extends Controller {

  sayHello() {
    console.log('Hello World!', this.element);
  }  

}
```

> 💡 `this.element` refers to the element that the controller is attached to. We can use that to verify that our controller is hooked up correctly in the console. The context of `this` is the `HelloWorldController`.

In the html, you need to make the button aware of the new function with an [Action Descriptor](https://stimulusjs.org/reference/actions#descriptors). Edit your button html to look like the following:

```html
<button data-action="click->hello-world#sayHello">Say Hello!</button>
```

The `data-action` property is what holds the action descriptor for stimulus. Here's the breakdown: `event->controller-name#methodName`. This tells stimulus to attach the `sayHello` method on the `HelloWorldController` to the button's `click` event. When you click the button, you should now see the console log in your browser!

![](https://i.imgur.com/dbG6uoi.png)

## ✅ Target the Textbox
Relevant Docs: [Targets](https://stimulusjs.org/reference/targets) | [Target Descriptors](https://stimulusjs.org/reference/targets#descriptors) | [Controller Target Properties](https://stimulusjs.org/reference/targets#properties)

**Tasks**
* Add a `static targets` array to the controller.
* Add a target called `textbox`.
* Connect the html with the target descriptor.
* Use the target in the `sayHello` method to print "Hello World!" in the textbox.

### Walkthrough

Let's begin by creating a special `targets` array at the top of the class, with a single value of `"textbox"`;

```javascript
export default class HelloWorldController extends Controller {
  static targets = ["textbox"];
```

Stimulus uses this to setup [various properties](https://stimulusjs.org/reference/targets#properties) that make it easy to use and work with your html elements. In this case, `textbox` would be generated into `textboxTarget`, `textboxTargets`, and `hasTextboxTarget`.

| Type | Name | Value |
| --- | --- | --- |
| Singular | `this.[name]Target` | The first matching target in scope |
| Plural | `this.[name]Targets` | An array of all matching targets in scope |
| Existential | `this.has[Name]Targets` | A boolean indicating whether this is a matching target in scope |

Change the `sayHello` function to use the target and write hello world with the value property.

```javascript
sayHello() {
  this.textboxTarget.value = "Hello world!";
}
```

Great! The final piece of the puzzle is to hook up the target to the specific html element. You do this by using the `data-target` attribute.

```html
<input type="text" data-target="hello-world.textbox"/>
```

Like actions, this syntax is pretty similar: `controller-name.targetName`. In this case, `hello-world` is the controller and `textbox` is the target name.

If done correctly, when you click the button, you should see "Hello world!" appear in the textbox!

![](https://i.imgur.com/2AdmvDB.png)

This concludes Lesson 1. On to [[🔗 Lesson 2|Lesson-2---Connect-a-Form]]!