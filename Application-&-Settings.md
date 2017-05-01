
# Settings

#### `log` - disable or enables logs, default: `false`

#### `adapter` - default application adapter, default: `VanillaJsAdapter`

#### `running` - [internal], true when application already running, default: `false`

#### `route` - user defined routing, default: `{}`

#### `start` - root url for application, default: `false`. If your define start like `start: /my-start-page`, then after application will be running, `Sirius` redirect application to `my-start-page` 

#### `controller_wrapper` - a shared methods for controllers, default: `{redirect: Sirius.redirect}`, see [Controllers page](https://github.com/fntz/sirius/wiki/Controllers-and-Routing)

#### `mix_logger_into_controller` - default: `true`,  see [Logger page](https://github.com/fntz/sirius/wiki/Logger)

#### `ignore_not_matched_urls` - default `true`, if true, then if your click on some url it's used browser for redirect to `not matched url`, if false, generate 'application:404' event

#### `log_filters` - filter for application log sources, default: `[]`, see [Logger page](https://github.com/fntz/sirius/wiki/Logger)

# Run app:

```coffee
settings = {
  ... 
}

Sirius.Application.run 
  settings
```

## Useful methods

### get current adapter:

```coffee
Sirius.Application.get_adapter().and_then (adapter) -> 
  
```

### get logger

```coffee
Sirius.Application.get_logger.info("my application log")
```



 
