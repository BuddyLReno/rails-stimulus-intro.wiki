[[⬅️  to Course Overview|Course Overview]] || [📝 Lesson 3 Feedback](https://github.com/BuddyLReno/rails-stimulus-intro/issues/new?assignees=&labels=feedback%2C+lesson+3&template=---lesson-3-feedback.md&title=) || [🐞 Lesson 3 Bug Report](https://github.com/BuddyLReno/rails-stimulus-intro/issues/new?assignees=&labels=bug%2C+lesson+3&template=---lesson-3-bug-report.md&title=)

We've got a form connected to our Stimulus controller but the form still uses a regular postback to do it's submission. Let's fix that by hooking into events supplied by Rails-ujs.

## ✅ Convert form to send via ajax and connect to Stimulus
Relevant docs: [Rails-ujs](https://guides.rubyonrails.org/working_with_javascript_in_rails.html) | [Rails-ujs event handlers](https://guides.rubyonrails.org/working_with_javascript_in_rails.html#rails-ujs-event-handlers)

**Tasks**
* Add `remote:true` to the form
* Add the `ajax:success` action to connect to the stimulus controller
* Console log to confirm the event was connected correctly

### Walkthrough

Converting rails to send forms with ajax is pretty simple. Add `remote:true` to the form tag. It should look like this.

```ruby
<%= simple_form_for @short_story, remote: true, data: { action: "keyup->short-story#validateForm" } do |form| %>
```

That will tell rails the form needs to be submitted using Rails-ujs instead of a simple form postback. During this process, Rails-ujs emits some [javascript events](https://guides.rubyonrails.org/working_with_javascript_in_rails.html#rails-ujs-event-handlers) that you can listen for and take advantage of. For now, we're going to use `ajax:success` and connect that to our stimulus controller.

Create a method in your stimulus controller called `ajaxSuccess()` and modify the data-action property of the form tag to add the new `ajax:success` action. Multiple actions are separated by a space.

```ruby
<%= simple_form_for @short_story, 
    remote: true, 
    data: { 
      action: "ajax:success->short-story#ajaxSuccess keyup->short-story#validateForm" 
    } do |form| %>
```

```javascript
ajaxSuccess() {
  console.log('Form submitted successfully!');
}
```