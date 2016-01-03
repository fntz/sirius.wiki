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
BaseModel     = 0
Binding       = 1
Collection    = 2
View          = 3
Routing       = 4
Application   = 5
Redirect      = 6 
Validation    = 7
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

If you want use logger into controller actions, set it with `mix_logger_into_controller` options, (`true` by default)

```coffee
Controller = 
  action: (params) ->
    logger.info("start action")

```


