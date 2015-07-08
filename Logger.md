Logger 
------

All actions which occur in `Sirius` (create indexes, binding, etc) logger.

For enable logging use `log` option.

```js
Sirius.Application.run({log: true})
```

By default `Sirius` write all logs with `console.log` method. You might redefine this behaviour:

```js

// log level is a INFO, DEBUG, WANR, ERROR

my_logger = function(log_level, message) {
  if (log_level == "ERROR")
    ajax.send(message); // send on server all ERROR logs
}

Sirius.Application.run({
  default_log_function: my_logger
})

```


Another useful option is a `log_filters`, for get logs only from whatever class (for example BaseModel). Possible classes:

```js
BaseModel   = 0  // all logs from models
BindHelper  = 1  // part logs from binding
Collection  = 2  // all logs from collections
Observer    = 3  // part logs from binding 
View        = 4  // from view
RouteSystem = 5  // from routing
ControlFlow = 6  // from routing
Application = 7  // from application
Redirect    = 8  // when call redirect method
Validator   = 9  // from validators
```

And use as

```js
Sirius.Application.run({
  log_filters : [0, 1, 2]
})
// or 
Sirius.Application.run({
  log_filters : ['BaseModel', 'Application', 'View']
})
```
