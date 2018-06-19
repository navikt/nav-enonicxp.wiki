# Task management in main.js #

## Abstract ##

Application specific task that is on a lower level than front end, needs to be registered in main.js

E.g.:
 * Translating content from cms2xp script to be more XP-ish
 * Dead link reports
 * User ID imports

## How it works ##

The main.js serves the client interface to execute tasks.

This is being served throug a web socket connection.

The front end interface listens for 'newTask' events to list the tasks.
It interprets the `elements` object and project the task.

There are two methods to register a task.

Method 1 example:
```javascript
{ elements: {
  tag: '<div class="card"></div>',
  elements: [
    {
      tag: '<progress id="progress" class="progress" value="0" max="10">',
      elements: []
    },
    {
      tag: '<button id="button" class="button">Action</button>',
      elements: []
    }
   ]
  },
  progress: [
    {
      id: 'progress', // points to the progress element
      value: 'progressval', // Is the listener key for progress value
      max: 'progressmax' // Is the listener key for progress max value
    }
  ],
  action: [
     {
       id: 'button', // Points to the button element
       emit: 'submit', // Is the emit key to send to the server
       action: 'go' // The value to send to the server
     }
  ]
}
```
Method 2 example:

```javascript
{
  isNew: true // Needed to call the right function on the client
  head: 'This is a heading',
  body: {
    elements: [
      tag: 'div',
      tagClass: [ 'card' ], // Or just 'card' if only one
      elements: [
        {
          tag: 'progress',
          tagClass: [ 'progress', 'is-info' ],
          id: 'progress'
          progress: {
            value: 'progressval', // Is the listener key for progress value
            max: 'progressmax'   // Is the listener key for progress max value
          }
        },
        {
          tag: 'button',
          tagClass: [ 'button', 'is-info' ],
          id: 'button',
          action: 'submit' // Is the emit key to send to the server
          text: 'Submit'
        }
      ]
    ]
  }
}
```
The second method is preferred, because there is less overhead. 

## Structure server side ##

All request enters the main.js controller

If its not a socket request it serves the front end. Other request is handled by the handleSockets lib.

To add a lib that does something specific with the requests you need to add it in the handleSocket lib

Here is how the handleSocket lib looks at writing moment
```javascript
var deadLinks = require('../deadLinks/deadLinks');
var translate = require('../translate/translate');

exports.handleSockets = function (io) {
    io.connect(function (socket) {
        deadLinks.handle(socket);
        translate.handle(socket);
    })
}
```

### Adding a task lib ###

Create a lib and register it to handleSockets lib

`handleSockets.js`
```javascript
var deadLinks = require('../deadLinks/deadLinks');
var translate = require('../translate/translate');
var userStore = require('../userStore/userStore');

exports.handleSockets = function (io) {
    io.connect(function (socket) {
        deadLinks.handle(socket);
        translate.handle(socket);
        userStore.handle(socket);
    })
}
```
Create task and register events

`userStore.js`

```javascript
exports.handle = function(socket) {
  var elements = createElements(); // Create elements
  socket.emit('newTask', elements);
  socket.on('importUsers' function(message) {
   importUsers(socket);
  });
}

function importUsers(socket) {
  // Some import users logic here
}
```

## Notes ##

To create async task you need to utilize the task lib from XP

To do updates on content, the function need to be done in a user context. Use context lib from XP