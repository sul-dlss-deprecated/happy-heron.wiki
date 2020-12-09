# Remote Forms 101

When Rails 5.2 came out, one of the new features was "remote forms." These aren't forms that are emotionally aloof nor have they relocated to some far-off zip code. Before pinning down what remote forms are, let's make clear what "local" forms are.

With local forms, the "classic" flavor of Rails forms, when they are submitted, an HTTP POST request is sent to the server at which point the form is processed (validated, saved, etc.) and the controller either renders the same form with errors or redirects to a new page to display to the user the changes they have made. Long story short: submitting the form results in a page change while the user's changes are handled in the request/response loop.

How are remote forms different? When the user submits the form, Rails uses the Turbolinks JavaScript library to send the form (typically via HTTP POST) to the controller via XHR (XMLHttpRequest, or "AJAX"), at which point the controller either sends back JSON (confirming success or listing errors) or redirects to another page. The Rails-UJS library sets up [hooks](https://github.com/rails/jquery-ujs/wiki/ajax#custom-events-fired-during-data-remote-requests) for our code to listen for events coming back from the server, and H2 is using Stimulus controllers to interact with these hooks. More on this later when we get into specific examples. For now... why does this matter? Why use remote forms at all? The basic notion here is to get errors in front of users faster (without page transitions) and to present to users a more reactive and responsive UI, which is more in line with current user expectations.

# Stimulus 101

Since we are using [Stimulus](https://stimulusjs.org/handbook/introduction) for as our primary JavaScript library for attaching custom client-side behavior in H2, including handling remote forms, let's make a brief foray into Stimulus basics. The three Stimulus entities you'll need to know about are controllers, targets, and actions:

* [Controller](https://stimulusjs.org/reference/controllers): A Stimulus controller is a file in `app/javascript/controllers/` that provides client-side behavior around a particular domain, such as attached files, contributors, or a contact form.
* [Target](https://stimulusjs.org/reference/targets): A Stimulus target is a reference to an HTML element, allowing a controller to read values from and write values to the HTML that is in the scope of the controller (more on scope later).
* [Action](https://stimulusjs.org/reference/actions): A Stimulus action is a binding between an event (click, select, submit) and a behavioral response that is invoked on the controller. A controller may define one or more actions.

Let's dive in with an example.

# Example: Embargo Date Validation

Let's take it from the inside (*i.e.*, the server) out (*i.e.*, to the client).

## Example: Form Validation (Server-side)



## Example: Rails Controller (Server-side)



## Example: Binding Stimulus within HTML (Served to Client)


## Example: Stimulus Controllers (Client-side)

Two controllers

# TBD: raw notes follow


* Naming conventions (from snake_case Rails models to kebab-case in Stimulus-land), documenting that we take whatever Rails gives us, translate it to Stimulus (also relates to controller naming)
  * For doing name translation, there is a helper method declared in the works controller called `normalize_key`, make sure your field is normalized here (you may only need to do this if the field on the Rails side contains an underscore)

* Where to declare validations in the app (forms, models, how to decide). Presence validation in the forms. Format validation in the models. Why? Allow drafts to be saved without required fields for deposit, but don't allow garbage values.
  * Validations are run on the server side and if not valid, errors are returned to the client in JSON form, which is built here: https://github.com/sul-dlss/happy-heron/pull/488/files#diff-942a894d5927e2ff25efe573323ff07a2a8a556c989b9fbd188a1f5b73cebf15R3-R6

* Remote forms 101 (submitting via XHR, + using stimulus hooks to retrieve and parse responses)
  * Add field target corresponding to controller to allow dispatching of errors
  * In your field controller (which is nested in the edit-deposit controller), make sure to add a data-action that handles the error event and runs your field controller's `error()` function
  * ... and a data-target for your field within the edit-deposit controller (e.g., `edit-deposit.embargo-dateField` for embargo date work, making sure to use Stimulus/JavaScript naming conventions, see above)

* Stimulus
  * Adding the expected error hook to controllers to handle remote form validation

# Examples

It may be useful to see multiple examples in the context of the pull requests where they originated:

* https://github.com/sul-dlss/happy-heron/pull/482/files
* https://github.com/sul-dlss/happy-heron/pull/488/files

