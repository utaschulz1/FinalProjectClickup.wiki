With [Clickup's API](https://clickup.com/api) you can get and post most of the parameters that are available in Clickup.

# How to add a security scheme to authenticate the Clickup API in Swagger UI using the personal token
There 2 ways to authorize access to the Clickup API
* Personal Token - use this, if you need the API for personal use, for example, for testing endpoints in Swagger UI
* OAuth2 Flow - use this, if you want to develope an Application that others can use

## Step 1 Adding security scheme
At the end of your code file add the following code:
``securitySchemes:

    ApiKeyAuth:

      type: apiKey

      name: Authorization

      in: header``
We use `Authorization`, because this is how the Clickup API calls

## STEP 2
At the end of each method that you want to give access to the Clickup API add the following code:
``security:
      - ApiKeyAuth: []``

>The `Authorize`field appears next to the server field.

![Authorize button appears in Swagger UI](https://github.com/utaschulz1/FinalProjectClickup/blob/main/Swagger%20Authenticate%20Screenshot.jpg)

## STEP 3 Adding API key
Go to your Clickup app. Copy the API key. You can find this token in your Clickup `user settings`, under the `Apps` section. At the top of the page you have the option to generate a personal token. These tokens will always begin with pk_.

Click on `Authorize` in Swaggger UI and paste the API key.

>Swagger will now pass the token in the Authorization header of the HTTP request when you test an endpoint in Swagger UI.

# How to Get a complete task with all fields

Prerequisite:
If you want to test the endpoint in Swagger, you have to make Swagger pass an Authorization header along with the HTTP request. To do this you need to [enter the API credentials in Swagger](https://github.com/utaschulz1/FinalProjectClickup/wiki/Clickup-API---Get-and-Post-field-data-from-tasks#how-to-add-a-security-scheme-for-authenticate-the-clickup-api-in-swagger-ui-using-the-personal-token).  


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