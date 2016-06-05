# More endpoints

I'll work in a new endpoint, a simple getter (C**R**UD) for a single `contact`. The idea is to have and endpoint like `/contacts/gustavo@example.com` and get all the information about that contact.

## The Read endpoint

After searching a lot, I found how to do it, let's start by how we need to make the query to DynamoDB

```js
var params = {
    TableName: table,
    Key:{
        "email": "gustavo@example.com"
    }
};

dynamo.getItem(params, cb);
```

i.e. We need to set the table name (again) and define a "Key" key in the hash that contains what we have defined in DynamoDB as the item identifier.

Let's see how we can define this endpoint in our `s-function.json`:

```js
/* FILE: mailer/contacts/s-function.json */
...
"endpoints": {
  {
    /* Our first endpoint */ 
    path: "contacts",
    method: "POST",    
    ...
  },
  {
    "path": "contacts/{email}",  /* first highlight */
    "method": "GET",
    "type": "AWS",
    "authorizationType": "none",
    "authorizerFunction": false,
    "apiKeyRequired": false,
    "requestParameters": {},
    "requestTemplates": "$${apiRequestContactReadTemplate}", /* second highlight */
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
}
...
```

The *first highlight* is where we can define that a variable will be passed in the endpoint path, and that is going to be called `email`.

The *second highlight* es where we declare that we are going to use a second *template* for this request definition. Where? In our `s-templates.json`:

```js
/* FILE: mailer/contacts/s-templates.json */
{
  "apiRequestContactCreateTemplate": {
    /* The template we defined before */
  },
  "apiRequestContactReadTemplate": {
    "application/json": {
      "operation": "read",
      "payload": {
        "Key": {
          "email": "$input.params('email')"
        }
      }
    }
  }
}
```

i.e. The `event` object we will receive in our *handler* will be a hash with two keys (`operation` and `payload`). The `operation` key will be useful in our handler in a moment. The `payload` key will be param we are going to pass to the `getItem` DynamoDB function, that's why I already included the "Key" key. With that `$input.params('email')` we will get the variable passed in the path.

The last thing: The handler. Let's see how it's going on.

```js
/* FILE: mailer/contacts/handler.js */
...
module.exports.handler = function(event, context, cb) {
  event.payload.TableName = 'mailer-contacts';

  switch(event.operation){
    case 'create':
      console.log("Creating contact for " + event.payload.Item.email);
      dynamo.putItem(event.payload, function(err, response){
        if(err)
          context.done(err);
        else
          context.succeed(event.payload.Item);
      });
      break;
    
    case 'read':
      console.log("Reading contact " + event.payload.Key.email);
      dynamo.getItem(event.payload, function(err, response){
        if(err)
          context.done(err);
        else
          context.succeed(response.Item);
      });
      break;
  }
};
```
If the `getItem` method does not return an error, then we'll call the `succeed` method with the `response.Item` value.

Note that I decided to remove the `tableName` key in my templates, and hardcode it in the `handler.js` file (we can refactor it later).

Related Commit: https://github.com/luctus/serverless-mailer/commit/fcc26907a8c553b8f2998c532681799dc88a2e67

##The Update endpoint

It's basically the same that I did for the first endpoint, because DynamoDB will replace the content of an item already exists.

Related Commit: https://github.com/luctus/serverless-mailer/commit/9e3d31506e6bce45b16e4597bee8d3c43063c77a

##The Delete endpoint

It's basically the same that I did for the second endpoint (the *Read* endpoint), but it calls the `deleteItem` method.

Related Commit: https://github.com/luctus/serverless-mailer/commit/c6e893df9a8e7f984bece80ba35933246b66c1c4