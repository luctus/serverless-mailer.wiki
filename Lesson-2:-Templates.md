Let's start cleaning up our first endpoint.

## Serverless Templates

We already know that every function in serverless has it's own `s-function.json` file, that defines the function, including the `handler` method, and the `endpoints`. We can define there how should be the request for our first operation. Plus, we'll use a template to maintain cleaner that file.

```js
/* FILE: mailer/contacts/s-function.js */
...
"endpoints": [
    {
      "path": "contacts",
      "method": "POST",
      "type": "AWS",
      "authorizationType": "none",
      "authorizerFunction": false,
      "apiKeyRequired": false,
      "requestParameters": {},
      "requestTemplates": "$${apiRequestContactCreateTemplate}",
      "responses": {
        "400": {
          "statusCode": "400"
        },
        "default": {
          "statusCode": "200",
          "responseParameters": {},
          "responseModels": {
            "application/json;charset=UTF-8": "Empty"
          },
          "responseTemplates": {
            "application/json;charset=UTF-8": ""
          }
        }
      }
    }
  ]
...
```

Did you note that `$${apiRequestContactCreateTemplate}` line?. This is going to be our first *template*, and these templates are defined in a file called ```s-templates.json```:

```js
/* FILE: mailer/contacts/s-templates.json */
{
  "apiRequestContactCreateTemplate": {
    "application/json": {
      "tableName": "mailer-contacts",
      "payload": {
        "Item": "$input.json('$')"
      }
    }
  }
}
```
And make a little modification here:

```js
/* FILE: mailer/contacts/handler.js */
...
module.exports.handler = function(event, context, cb) {

  event.payload.TableName = event.tableName;
  dynamo.putItem(event.payload, function(err, response){
 
...
```
See how we are forcing that `TableName` property to the `payload`.

Now, we can call this API simply with this params:

```js
{
    "firstName": "Gustavo",
    "lastName": "Garcia",
    "email": "gustavo@example.com"
}
```
Related Commit: https://github.com/luctus/serverless-mailer/commit/fd06e7afb50087cb32a8bd2668c3bf3c97975478
