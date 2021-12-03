With [Clickup's API](https://clickup.com/api) you can get and post most of the parameters that are available in Clickup.

# How to add a security scheme to authenticate the Clickup API in Swagger UI using the personal token
There are 2 ways to authorize access to the Clickup API
* Personal Token - use this, if you need the API for personal use, for example, for testing endpoints in Swagger UI
* OAuth2 Flow - use this, if you want to develope an Application that others can use

Here, the personal token method will be described.

## Step 1 Adding security scheme
At the end of your code file add the following code:

```
securitySchemes:
    ApiKeyAuth:
      type: apiKey
      name: Authorization
      in: header
```



## STEP 2 Applying security
At the end of each method that you want to give access to the Clickup API add the following code:

```
security:
   -ApiKeyAuth: []
```

>The `Authorize`field appears next to the server field.

![Authorize button appears in Swagger UI](https://github.com/utaschulz1/FinalProjectClickup/blob/main/Swagger%20Authenticate%20Screenshot.jpg)

## STEP 3 Adding API key
Go to your Clickup app. Copy the API key. You can find this token in your Clickup `user settings`, under the `Apps` section. At the top of the page you have the option to generate a personal token. These tokens will always begin with pk_.

Click on `Authorize` in Swaggger UI and paste the API key.

>Swagger will now pass the token in the Authorization header of the HTTP request when you test an endpoint in Swagger UI.

# How to Get a complete task with all fields

Prerequisite:
Authorization by [Personal Token or OAuth2 Flow](http://clickup.com/api).

If you want to test the endpoint in Swagger, you have to make Swagger pass an Authorization header along with the HTTP request. To do this you need to [enter the API credentials in Swagger](https://github.com/utaschulz1/FinalProjectClickup/wiki/Clickup-API---Get-and-Post-field-data-from-tasks#how-to-add-a-security-scheme-to-authenticate-the-clickup-api-in-swagger-ui-using-the-personal-token).  

## STEP 1 Writing the method

Place the method like this:

`GET`https://api.clickup.com/api/v2/task/task_id/?custom_task_ids=&team_id=&include_subtasks=

## STEP 2 Specify task_id
If you want to call the task by its ID , then this is the only parameter that you have to fill in.

task_id is the main parameter. You find it at the end of the link of your task.

https://app.clickup.com/t/1vxbmem

`GET`https://api.clickup.com/api/v2/task/1vxbmem/?custom_task_ids=&team_id=&include_subtasks=

![Find task ID](https://github.com/utaschulz1/FinalProjectClickup/blob/main/Task_ID%20screenshot.jpg)

## STEP 3 Specify a task by using its name instead of the ID
You can also use the name (PO12345 in the screenshot above) of the task instead of the ID in this parameter. In this case you have to set custom_task_id true.

You also need to specify the parameter `team_id`. _Team_ is legacy for _Workspace_. You still find _Team_ in the links. If you click on your workspace level you will find the workspace ID (see screenshot below).

`GET`https://api.clickup.com/api/v2/task/PO12345/?custom_task_ids=true&team_id=24337696&include_subtasks=

NOTE: You have to authorize the access to the global workspace by using the OAuth2 flow `Get Authorized Teams` (remember, _team_ is legacy for _workspace_). See [OAuth2 Flow](http://clickup.com/api).

![Find workspace-team ID](https://github.com/utaschulz1/FinalProjectClickup/blob/main/Workspace%20link%20called%20team%20screenshot.jpg)

## STEP 4 Call Subtasks as well
To call all subtask just set the parameter subtask=true:

`GET`https://api.clickup.com/api/v2/task/1vxbmem/?custom_task_ids=&team_id=&include_subtasks=true

# How to Get all custom fields that were created in a specific list

# How to Post a field value into a field in a specific task

# API: Supported field types of custom fields
Usually you would use a string. However, in some cases an integer might be returned. 
The following field type are supported for use with the API:
* "url": 0,
* "drop_down": 1,
* "email": 2,
* "phone": 3,
* "date": 4,
* "text": 5,
* "checkbox": 6,
* "number": 7,
* "currency": 8,
* "tasks": 9,
* "users": 10,
* "emoji": 11,
* "labels": 13,
* "automatic_progress": 14,
* "manual_progress": 15,
* "short_text": 16