# Form view
## About form view
### What is a form in Clickup
The form builder comes as a Clickup view, called form view. Therefore, the form you created is dependent on a space or a list. 

_It is displayed as the form view in the view bar._

It pulls its data fields, also custom fields, from the space or the list that it belongs to. If you create custom fields in your form, they will be save in the space or list, that the form belongs to. 

Every submit creates a task with the submitted data. The form data will be submitted as a task to the list the form belongs to. If the form was created on a space level, it will be submitted to any list in that space. In this case you have to point it to a target list. 

You can also point different forms to the same list, for example a list for all feedbacks submitted by forms for various projects. 
### Where can you create a form view
* in a space 
* in a list
### Where can you use the form
You can point the submitted form data to any list within the space that the form belongs to. If you create it on list level the submitted data set will be saved as task to that list.

The form itself is a Clickup view. You will not be able to move it. You can duplicate and adjust it as you want.
However, you can move lists. So, if you create your form on a list level, you will be able to duplicate that list and move it to where you need it. 

## How to create a form
In this tutorial you will learn how to create [this feedback request form](https://forms.clickup.com/f/q6q90-421/39GX9VJVNK2FT4X2VL?Email=xxxxx).

This is a feedback request form that you can duplicate and adjust for each project that you completed to ask your client for feedback and to contribute to your testimonial feature on your website. 
### Why keeping a feedback form in Clickup and not on your website
It is practical to collect project feedback in Clickup, because this is where the project lives. Here it is easy to check the testimonial and suggestions of the client, get back to the client for clarifications and approvement and implement lessons learned in existing workflows or templates for the next time.
Using the status field and the Clickup API you can get testimonial data to your website.

### Prerequisites
You need to have created a space, and a list in that space. In this example the space we use is called _Translations_. The list we use is called _Testimonials_.

### STEP 1 Opening new view options
For this tutorial, we will create a form on space level. On list level, the steps are the same. There are 2 differences on list level: You would not be able to choose which list the form will be created in, and you could move the list including the form to elsewhere in your workspace. 

On space level, go to your view bar and click on `+View`

> The dropdown menu with all options to create views is displayed.

### STEP 2 Creating the new form

In the dropdown menu, click on `Form`, enter a name into the active field, and click on `Add view`.

> Your new empty form with Clickup avatar and your title is displayed and the settings menu is opend.

### STEP 3 Configuring form options

In the configuration menu do this:
* point to the list the data sets will be saved to

>Remember: Datasets will be saved as tasks. Tasks need to live in a list.

Optionally, you can do this:
* add one or more assignees
* select a [task template](https://github.com/utaschulz1/FinalProjectClickup/wiki/1-Getting-startet-with-Clickup#templates) - With or without target task template all your form fields will be created in the target task. But you can create additional fields in the template that are supposed to be filled in later or [trigger an action](https://github.com/utaschulz1/FinalProjectClickup/wiki/1-Getting-startet-with-Clickup#how-to-trigger-actions): `IF` form field A changes to value X `THEN` change custom field B / priority / status /... to value Y.
* add redirect URL - Instead of the confirmation message you can point to a webpage. Note: If you use `embed code` for the form, it is impossible to use the redirect URL for security reasons.
* select theme and button color
* decide if you want the Clickup label at the bottom of the form
* decide if you want recaptcha on your form
* click on the Clickup avatar on the form to upload an image
* click on the description field on the form to enter a description for the reader

>Click on the view mode to see the result

For cleaner working space close the configuration options by clicking on the gear icon. Also collaps the navigation panel.

### STEP 4 Adding data fields
Drag and drop the data fields onto the form. Drag and drop them up and down to bring the fields into the desired order.

The field _Task name_ and _task description_ will be the title and the description of the task, that will be created on submitting the form. They will be most visible for later on. If no task name is submitted, it will default to _Form Submission + Time stamp_

In the example the task title is pre-filled with the project number and is a hidden field. The description will be used forare used for the testimonial request. 

### STEP 5 Filling out labels and response fields

### STEP 6 View and share

## About processing form data
* processing data  from one dataset, that is, from one task
* processing data from many datasets, that is, from many tasks

### What can you do with one dataset in a task
In the example we collected a dataset from one client. The result was a task in a list. You can:
* download the dataset as CSV
* automatically trigger actions depending on values of a data field
* use an API to get the data from [supported fields types](https://github.com/utaschulz1/FinalProjectClickup/wiki/Clickup-API---Get-form-data#api-supported-field-types-of-custom-fields) of your custom fields to wherever you need them

### What can you do with many datasets from many tasks
Let's say you have collected many feedback tasks with testimonials from projects. Now you would like to sort project depending on their rating. Or you collected many datasets from a vendor application form, for example translators who submitted their rates and language combination. Now you want to filter for a certain Language combination and sort by price per word. Or you use a form to calculate your project cost and now you would like to create a culmulative invoice for all projects of this month for one client.
To do this you can:
* create several views to display the datasets filtered and sorted by field values, priorities or status
* calculate field values in a table view

