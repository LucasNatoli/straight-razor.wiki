## Instalacion

`npm install --save express-session`

## Implementacion

```javascript
const express = require('express'),
  bodyParser = require('body-parser'),
  db = require('./db'),
  router = require('./router'), 
  session = require('express-session')

var app = express()
app.set('trust proxy', 1) // trust first proxy
app.use(session({
  secret: 'keyboard cat',
  resave: false,
  saveUninitialized: true,
  cookie: { secure: true }
}))
```

For using secure cookies in production, but allowing for testing in development, the following is an example of enabling this setup based on ' `NODE_ENV` in express:

```javascript
var app = express()
var sess = {
  secret: 'keyboard cat',
  cookie: {}
}
 
if (app.get('env') === 'production') {
  app.set('trust proxy', 1) // trust first proxy
  sess.cookie.secure = true // serve secure cookies
}
```