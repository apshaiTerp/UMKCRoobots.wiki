# Roobot-Rest Service

This is a summary of the REST endpoints currently implemented and some data to support them:

## Overview

The root API is currently here:
```    http://70.94.39.41:8080/```

All endpoints right now derive from this root.

## /login

I've implemented a login API to get user information.  POST is the only supported operation for this endpoint.  I've added some passwords for users, because it seems weird not to have them, but here are basics:

### Message Body

The message body has the JSON format of:
```    { "userName" : <userName>, "password", <password> }```

Right now, both fields have to have a value, but I don't actually validate against the password yet.

Here's an example user:
```    
    { "userID": NumberLong(1),
      "userName": "apshaiterp",
      "firstName": "Adam",
      "lastName": "Carter",
      "emailAddress": "arcbpc@mail.umkc.edu"
    }
```

## /inbox

This is the main endpoint for getting all user Emails.  GET is the only supported operation.

### Params

* id - The User ID
* limit (Optional) - The number of emails to return.  20 by default

This command is pretty straight forward:
```
   http://70.94.39.41:8080/inbox/id=<userID>
   http://70.94.39.41:8080/inbox/id=<userID>&limit=10
```

This will retrieve a list of header data for all emails in a user's inbox.  The resulting JSON should look like this:
```
    {
      "inboxList": [
        {
          "emailID": 2,
          "sender": "someone@nodomain.com",
          "dateSent": 1492214938617,
          "subject": "Blarg"
        },
        {
          "emailID": 1,
          "sender": "noone@nodomain.com",
          "dateSent": 1492214881936,
          "subject": "Test Email"
        }
      ]
    }
```

## /outbox

This is the main endpoint for getting all user-sent emails  Not sure we need this, but the symmetry makes me feel good.  GET is the only supported operation.

### Params

* id - The User ID
* limit (Optional) - The number of emails to return.  20 by default

This command is pretty straight forward:
```
   http://70.94.39.41:8080/outbox/id=<userID>
   http://70.94.39.41:8080/outbox/id=<userID>&limit=10
```

This will retrieve a list of header data for all emails in a user's inbox.  The resulting JSON should look like this:
```
    {
      "outboxList": [
        {
          "emailID": 4,
          "recipient": "someone@nodomain.com",
          "dateSent": 1492214938617,
          "subject": "Blarg"
        },
        {
          "emailID": 3,
          "recipient": "noone@nodomain.com",
          "dateSent": 1492214881936,
          "subject": "Test Email"
        }
      ]
    }
```

## /email

This is the main method for interacting with single Email objects.  GET, POST, and DELETE are currently supported.  I'll probably implement a PUT once I get around to it, since it might be helpful depending on how we do the NLP output.





