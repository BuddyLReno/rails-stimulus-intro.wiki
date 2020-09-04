[[⬅️  to Course Overview|Course Overview]] || [📝 Lesson 2 Feedback](https://github.com/BuddyLReno/rails-stimulus-intro/issues/new?assignees=&labels=feedback%2C+lesson+2&template=---lesson-2-feedback.md&title=) || [🐞 Lesson 2 Bug Report](https://github.com/BuddyLReno/rails-stimulus-intro/issues/new?assignees=&labels=bug%2C+lesson+2&template=---lesson-2-bug-report.md&title=)

In this lesson, we're going to start working with the Short Stories form. This form is a Rails `simple_form` that contains inputs for a title and description. The form we're going to create a stimulus controller for, exists at `/app/views/short_stories/_short_story_form.html.erb`. In your browser, navigating to http://localhost:3000/short-stories should take you to a simple page with a "New Story" link on it. Adding new stories will add them to the local database and display them on that initial index page below the "New Story" link.

Let's start by creating the `ShortStoriesController` and Adding the targets we want to work with.

## ✅ Create the controller and add initial targets
Relevant Docs: [Controllers](https://stimulusjs.org/reference/controllers) | [Targets](https://stimulusjs.org/reference/targets) | [Target Descriptors](https://stimulusjs.org/reference/targets#descriptors)

**Tasks**
* Create the `ShortStoryController`
* Add targets for:
  * `title` - title textbox
  * `storyText` - textarea input
  * `submitButton` - form submit button

### Walkthrough

In `app/frontend/controllers` create a new file called `short_story_controller.js` with this content:

```javascript
import { Controller } from 'stimulus';

export default class ShortStoryController extends Controller {
  static targets = [
    'submitButton',
    'title',
    'storyText'
  ];
}
```

In the `_short_story_form.html.erb` file, we need to hook up the controller and all the targets. 

To the main section element, add the `data-controller` attribute:

```html
<section class="Card"
  data-controller="short-story"
```
The html targets are a little different since their being built with ruby. Update each input's data hash with the appropriate targets:

**Title input**
```ruby
<%= form.input :title, 
  input_html: { 
    class: "Card-input",
    data: { target: "short-story.title" }
  }
%>
```

**Story Text textarea**
```ruby
<%= form.input :story_text, 
  as: :text, 
  input_html: { 
    class: "Card-textarea",
    data: { target: "short-story.storyText" }
  }
%>
```

**Submit Button**
```ruby
<%= form.submit "Save", 
  disable_with: 'Saving...', 
  data: {
    target: "short-story.submitButton"
  }
%>
```

## ✅ Disable submit button on load
Relevant docs: [Lifecycle Callbacks](https://stimulusjs.org/reference/lifecycle-callbacks) | [Connection](https://stimulusjs.org/reference/lifecycle-callbacks#connection)

**Tasks**
* Add `connect` lifecycle method
* Use `connect` to disable submit button.
* Refactor with a setter

## Walkthrough

Now that the controller is attached, we want the form to disable the submit button until content is added. Stimulus offers a few lifecycle methods, one of which, `connect`, would be super useful to do this. Using the `connect` lifecycle method, the button can be disabled everytime the controller attaches to the form.  Here's a quick overview of the various lifecycle methods available:

| Method | Invoked by Stimulus |
| --- | --- |
| `initialize()` | Once, when the controller is first instantiated |
| `connect()` | Anytime the controller is connected to the DOM | 
| `disconnect()` | Anytime the controller is disconnected from the DOM |

Start by adding the `connect` method to the controller with a console log.

```javascript
connect() {
  console.log('Yo Adrian, I did it!');
}
```

Reloading your page should show the log in the console! This will occur every time the controller is connected to the DOM. If you dynamically add another bit of html to the page with the `data-controller="short-story"` attribute, stimulus will add a new instance of the `ShortStoryController` and run the lifecycle methods. You would then see a new console log happen for the new instance. This does not overwrite other instances of existing controllers of the same type. You can create small micro controllers (for things like controlling [lottie animations](https://airbnb.design/lottie/)) that won't interfere with one another when multiple exist on the page at the same time.

Time to disable the submit button. Replace the console log with the code to disable the submitButtonTarget.
```javascript
connect() {
  this.submitButtonTarget.disabled = value;
}
```

If done correctly, the submit button should be disabled when you refresh your browser.

![](https://i.imgur.com/v4hd2kn.png)

## ✅ Refactor with a Setter
Relevant docs: [Getters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get) | [Setters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/set) | [Controllers simplify refactoring](https://stimulusjs.org/handbook/hello-stimulus#controllers-simplify-refactoring)

**Tasks**
* Create a setter called `disableForm`
* Move the disabling of the submit button to the setter.
* Use the setter instead in the `connect` method.

### Walkthrough

Getters and Setters are cool in that they allow you to define simple and complex properties for javascript classes. I don't personally want to type `this.submitButtonTarget.disabled` every time I need to enable or disable the button. We can make this easier to read using a setter.