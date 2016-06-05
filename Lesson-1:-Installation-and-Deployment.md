# Install the Serverless Framework

You can follow the instructions from the [Serverless repo](https://github.com/serverless/serverless), basically:

```
$ npm install -g serverless
```
You will be asked for some information, and finally, you will have the `serverless` command (and the `sls` alias).

## Create your project
```
$ sls project create
```
I called this project `serverless-mailer`. You will be asked again for some parameters...


## Create the first endpoint

We are going to build a basic CRUD for the contacts entity.
```
$ sls function create contacts
```
But it's recommended to put your functions inside a folder, so, let's do it this way:
```
$ sls function create mailer/contacts
```

Here, we'll use the `dynamodb-doc` npm module, so, let's add it as a dependency:
```js
/* FILE: package.json */
...
"dependencies": {
  "dynamodb": "^0.3.6",
  "dynamodb-doc": "^1.0.0"
}
```
And then install this modules locally:
```
$ npm install --save dynamodb
$ npm install --save dynamodb-doc
```

As you can see in the [dynamodb-doc documentation](https://www.npmjs.com/package/dynamodb-doc#dynamodb-document-sdk)

This is how we should *put* a new element into the DB:
```js
var params = {};
params.TableName = "Shopping Cart";
params.Item = {PartId       : "CPU1",
               OnSale       : false,
               Discount     : null,
               Compatible   : {Motherboards : ["MB1", "MB2"],
                               RAM          : ["RAM1"]}}; 
docClient.putItem(params, pfunc);
```
Basically, we need to send a hash with the `TableName` and `Item` keys. Here, we'll jump to the DynamoDB console and will create a new table called `mailer-contacts`, with a primary key called `email`.

Now, let's update a basic property of our new function:
```js
/* FILE: /mailer/contacts/s-function.json */
...
  "handler": "mailer/contacts/handler.handler",
...
```
I don't know why (yet), when we create a function within a relative path, this property doesn't have this path included.

It's time. Let's go for our **C**RUD (we are going to start by the Create operation).

```
/* FILE: /mailer/contacts/handler.js */
'use strict';

var doc = require('dynamodb-doc');
var dynamo = new doc.DynamoDB();

module.exports.handler = function(event, context, cb) {

  dynamo.putItem(event.payload, function(err, response){
    if(err)
      context.done(err);
    else
      context.succeed(event.payload.Item);
  });

};
```

It means that, we will need to send this data in the endpoint:
```js
{
    "payload": {
        "TableName": "mailer-contacts",
        "Item": {
            "firstName": "Gustavo",
            "lastName": "Garcia",
            "email": "gustavo@example.com"
        }
    }
}
```

## Deploy the first function

```
$ sls dash deploy
```
select the function and the endpoint and then, select deploy and <ENTER>. Voila!

Don't forget to add DynamoDB permissions to the new role in the AWS IAM console, this is an example:

```js
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "Stmt1463024046000",
            "Effect": "Allow",
            "Action": [
                "dynamodb:*"
            ],
            "Resource": [
                "arn:aws:dynamodb:us-east-1:039562630291:table/mailer-contacts"
            ]
        }
    ]
}
```
Too much information to the final user? Let's wait for the Lesson 2.

## Related commits
https://github.com/luctus/serverless-mailer/commit/e308aa206cc90b6793cb3a231c7b10ccb265c0e4