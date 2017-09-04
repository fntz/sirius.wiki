Logger 
------

All actions which occur in `Sirius` (create indexes, binding, etc) logged.

For example, on application start (TodoMVC)

```coffee
INFO: [APPLICATION] Logger is enabled? true
INFO: [APPLICATION] Log filters: BaseModel,Binding,Collection,View,Routing,Application,Redirect,Validation,Transformer
INFO: [APPLICATION] Adapter: JQueryAdapter
```

### available options

1. `log` - enable or disable logs
2. `default_log_function` - method for write all messages in application
3. `log_filters` - filter by internal `Sirius` classes (does not work with User defined classes)
4. `mix_logger_into_controller` - makes available `logger` inside controller actions


For enable logging use `log` option.

```js
Sirius.Application.run({log: true})
```

By default `Sirius` write all logs with `console.log` method. You might redefine this:

```js

// log levels: INFO, DEBUG, WARN, ERROR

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
Transformer   = 8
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

Get all logs from all internal classes (pass `all` as value): 

```coffee
Sirius.Application.run({
  log_filters : 'all'
})
```

If you want to use logger into controller actions, set `mix_logger_into_controller` options, (`true` by default)

```coffee
Controller = 
  action: (params) ->
    logger.info("start action")

Sirius.Application.run
    mix_logger_into_controller: true

```


