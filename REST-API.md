# Roobot-Rest Service

This is a summary of the REST endpoints currently implemented and some data to support them:

## Overview

The root API is currently here:
```    http://70.94.39.41:8080/```

All endpoints right now derive from this root.

## /login

I've implemented a login API to get user information.  POST is the only supported operation for this endpoint.  I've added some passwords for users, because it seems weird not to have them, but here are basics:

### Message Body

This command is as follows:
```
   http://70.94.39.41:8080/login
```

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
   http://70.94.39.41:8080/inbox?id=<userID>
   http://70.94.39.41:8080/inbox?id=<userID>&limit=10
```

This will retrieve a list of header data for all emails in a user's inbox.  The content returned is sorted from newest to oldest (based on dateSent).  The resulting JSON should look like this:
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
   http://70.94.39.41:8080/outbox?id=<userID>
   http://70.94.39.41:8080/outbox?id=<userID>&limit=10
```

This will retrieve a list of header data for all emails in a user's inbox.  The content returned is sorted from newest to oldest (based on dateSent).  The resulting JSON should look like this:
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

### GET Request

* id - The Email ID

This command is also pretty straight forward:
```
   http://70.94.39.41:8080/email?id=<emailID>
```

A full response looks something like this:
```
{
  "emailID": 6,
  "sender": "bjctgc@mail.umkc.edu",
  "senderID": 3,
  "recipient": "arcbpc@mail.umkc.edu",
  "recipientID": 1,
  "subject": "Let's Get Together, Yeah Yeah Yeah",
  "dateSent": 1492304702672,
  "messageBody": "I would like to meet with you tomorrow. If that does not work for you, I can stop by 4/17/2016 at 5pm.\n\nI can also talk with you over the phone this afternoon.",
  "processedMessage": "I would like to meet with you <a href=\"#\" style=\"text-decoration:none;display:block,inline;\"><span style=\"white-space:nowrap\" onclick=\"mycalendarfunc(4)\">tomorrow</span></a>. If that does not work for you, I can stop by <a href=\"#\" style=\"text-decoration:none;display:block,inline;\"><span style=\"white-space:nowrap\" onclick=\"mycalendarfunc(5)\">4/17/2016 at 5pm</span></a>.\n\nI can also talk with you over the phone <a href=\"#\" style=\"text-decoration:none;display:block,inline;\"><span style=\"white-space:nowrap\" onclick=\"mycalendarfunc(6)\">this afternoon</span></a>.",
  "calHints": [
    {
      "eventID": 4,
      "origEmailID": 6,
      "hostUserID": 1,
      "date": "2017-04-16",
      "time": "20:00:00",
      "meetWithName": "Capps, Bill",
      "meetWithAddress": "bjctgc@mail.umkc.edu",
      "subject": "Let's Get Together, Yeah Yeah Yeah",
      "eventNotes": ""
    },
    {
      "eventID": 5,
      "origEmailID": 6,
      "hostUserID": 1,
      "date": "2016-04-17",
      "time": "17:00:00",
      "meetWithName": "Capps, Bill",
      "meetWithAddress": "bjctgc@mail.umkc.edu",
      "subject": "Let's Get Together, Yeah Yeah Yeah",
      "eventNotes": ""
    },
    {
      "eventID": 6,
      "origEmailID": 6,
      "hostUserID": 1,
      "date": "2017-04-15",
      "time": "12:00:00",
      "meetWithName": "Capps, Bill",
      "meetWithAddress": "bjctgc@mail.umkc.edu",
      "subject": "Let's Get Together, Yeah Yeah Yeah",
      "eventNotes": ""
    }
  ]
}
```

### POST Request

The POST message has the following required fields:
* sender - The email address of the user who sent (or is sending) this message
* recipient - The email address of the user (currently only one) to whom we are sending this email
* subject - The subject line of the email
* messageBody - The actual contents of the email

The following fields are optional:
* senderID - The system userID of the person sending this email (This may not exist)
* recipientID - The system userID of the person sending this email (This may not exist)
* dateSent - If a value is provided here, it will be used, otherwise the system date will be used.

A sample request body might look like this:
```
{ "sender": "someone@nodomain.com",
  "recipient":"arcbpc@mail.umkc.edu",
  "recipientID": 1,
  "subject": "Blarg",
  "messageBody": "This is a BUNCH of text for no good reason."
}
```

### DELETE Request

In format this is almost identical to the POST, except the only required (and used) field is emailID.  The email containing that emailID will then be deleted.

## /calhint

This is one of two endpoints to support our discovered events.  Those under the hint section here are the same as reported under the email object.  Essentially, items that are still hints are meetings that could be recommended so that they can be scheduled.  This endpoint only supports the GET operation.

### GET params

This command is as follows:
```
   http://70.94.39.41:8080/calhint?id=<eventID>
```

An example return JSON is as follows:
```
{
  "eventID": 7,
  "origEmailID": 7,
  "hostUserID": 1,
  "date": "2017-04-16",
  "time": "20:30:00",
  "meetWithName": "Capps, Bill",
  "meetWithAddress": "bjctgc@mail.umkc.edu",
  "subject": "Let's Get Together, Yeah Yeah Yeah",
  "eventNotes": ""
}
```

## /calevent

This is the second of two endpoints to support our discovered events.  Those under the event section here are activities that have been booked.  The format of the object is identical, though some values may change based on user feedback.  At this time, we do not purge the event from /calhist, so the potential exists that we could create duplicates.

### params

There are two parameters, and you should not use both at the same time.
* eventid - A specific calendar event we want to find
* userid - This will return all scheduled events for a given user

This command is as follows:
```
   http://70.94.39.41:8080/calevent?eventid=<eventID>
   http://70.94.39.41:8080/calevent?userid=<userID>
```

An example return JSON is as follows:
```
{
  "eventID": 7,
  "origEmailID": 7,
  "hostUserID": 1,
  "date": "2017-04-16",
  "time": "20:30:00",
  "meetWithName": "Capps, Bill",
  "meetWithAddress": "bjctgc@mail.umkc.edu",
  "subject": "Let's Get Together, Yeah Yeah Yeah",
  "eventNotes": ""
}
```



