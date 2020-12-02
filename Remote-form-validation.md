(Stimulus, XHR, and server-based validations)

* Naming conventions (from snake_case Rails models to kebab-case in Stimulus-land), documenting that we take whatever Rails gives us, translate it to Stimulus (also relates to controller naming)
  * For doing name translation, there is a helper method declared in the works controller called `normalize_key`, make sure your field is normalized here (you may only need to do this if the field on the Rails side contains an underscore)
* Where to declare validations in the app (forms, models, how to decide). Presence validation in the forms. Format validation in the models. Why? Allow drafts to be saved without required fields for deposit, but don't allow garbage values.
  * Validations are run on the server side and if not valid, errors are returned to the client in JSON form, which is built here: https://github.com/sul-dlss/happy-heron/pull/488/files#diff-942a894d5927e2ff25efe573323ff07a2a8a556c989b9fbd188a1f5b73cebf15R3-R6
* Stimulus 101 (controllers, targets, actions)
  * Adding the expected error hook to controllers to handle remote form validation
* Remote forms 101 (submitting via XHR, + using stimulus hooks to retrieve and parse responses)
  * Add field target corresponding to controller to allow dispatching of errors
  * In your field controller (which is nested in the edit-deposit controller), make sure to add a data-action that handles the error event and runs your field controller's `error()` function
  * ... and a data-target for your field within the edit-deposit controller (e.g., `edit-deposit.embargo-dateField` for embargo date work, making sure to use Stimulus/JavaScript naming conventions, see above)
* Example PRs:
  * https://github.com/sul-dlss/happy-heron/pull/482
  * https://github.com/sul-dlss/happy-heron/pull/488

