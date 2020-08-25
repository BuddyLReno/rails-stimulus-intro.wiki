[[⬅️  to Course Overview|Course Overview]] || [[🚶‍♂️ Lesson 1 Walkthrough|Lesson-1-Walkthrough]] || [📝 Lesson 1 Feedback](https://github.com/BuddyLReno/rails-stimulus-intro/issues/new?labels=feedback%2C+lesson%201) || [🐞 Lesson 1 Bug Report](https://github.com/BuddyLReno/rails-stimulus-intro/issues/new?labels=bug%2C+lesson%201)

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

## ✅ Create your first controller

Relevant Docs: [Controllers](https://stimulusjs.org/reference/controllers) | [Actions](https://stimulusjs.org/reference/actions)

**Tasks**
* Create a file called `hello_world_controller.js` in `app/frontend/controllers`
* Add initial HelloWorldController class.
* Connect the HelloWorldController to the `<div>` wrapper.
* Add a target to run a function when the button is clicked.
* Use the function to insert a message in the textbox.
