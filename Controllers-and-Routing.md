Controllers and Routing
------------------------

Controllers 
===========


Controllers in Sirius is a just javascript function or object with set of functions.

```js
MyController = {
  
  action: function(param1, param2) {
    // code 
  }

}
```

This is simple. But routing provide some useful filter for controller. First of all it a `before` and `after` filter. By default `Sirius` find some method with name as `before_x`, where `x` is a action name, the same for `after`. 

```coffee
# routing:
"click #element" :  
  controller: MyController 
  action: "click"
  before: "b_click"


MyController = 
  action: (params) -> 
    console.log "click "
  
  b_click: () ->
    console.log "before click"

  after_action: () ->
    console.log "after click"  

```
When you click on `#element` then in console, you might see:

```txt
before click
click
after click
```

As you can see `Sirius` find `after` filter.

Another method is a `guard`. This method must return boolean value, and if guard return true, action called, otherwise action not called. Short example.

```coffee
# routing:
"click #element": controller: MyController, action: "click", guard: "guard_method"

MyController:
  x = 0
  guard: () -> 
    return true if x is 0 
    false
  
  click: () ->
    console.log "click!"
    x = 1 

```
Now, if you click on `#element`, you might see in console `click!`, but if you click on `#element` again, you will not see anything.

Before now data flow:

```text

event -> [routing] -> guard ~> true -> before -> action -> after
                            ~> false -> nothing    
```

Routing
========

Routing it's a main part of `Sirius` application, all entry point of app can be found here. 

If you work with server side framework, you should know about routing. But in `Sirius` as frontend framework, routing a similar conept, but with one note, routing in Sirius Framework not only for 
url changes but for all events in system, yes it's a key events, mouse events, and custom javascript events. You might define all events as route, it is useful and simple. All events in one place it's cool.

```coffee
route = 
  "application:run" : controller: MainController, action: "run"
  "click #some-selector:first" : controller: SelectorController, action: "click"
  "/show": controller: UrlController, action: "show"
  "show/1": () -> console.log("as fn") 
```

This simple. Routing is a just javascript object, where keys string with events, and values is a function or object with two requred fields `action` and `controller`, another fields not required.

A small note about url routing, `Sirius` transform hash-based routing into plain routing and via versa if browser support or not support `pushState` event, also it transform all `href` for `<a>` tag. It controlled with `use_hash_routing_for_old_browsers` directive in application config (by default true).

Pass params into controller from routing
=========================================

See simple example:

```coffee
# map one param
"/show/:id": (id) ->  
# all params
"/posts/show/*": (p1, p2, p3, params...) ->
# only numeric params
"/posts/[0-9]+" : (post_id) -> 
```

This map params from routing and pass into controller actions. You might use regexp, or use params which start with `:` for routing.

For work with events, the same simple, with event routing, first param it's a `Event` object:

```coffee
"click #element" : (event) ->
```

Another useful method for routing and controllers is a `data` method. It's useful only for mouse\key events, not for `urls`. See example.

```coffee

"click #element" : (event) ->
  data_name = event.element.extract("data-name") # some like this
  classes = event.element.getClasses

```

It's verbose. Use `data` for element properties extraction:

```coffee
"click #element" : 
  controller: MyController 
  action: "click"
  data: ["class", "data-name"] # or possible just "class" if you want one property

MyController = 
  action: (event, classes, data_name) -> 

```

So simple.


Wrap controllers
=================

Sometimes you need mix some methods into controller and just use it as regular methods from controller scope, for this use 

`controller_wrapper` options. Example:

```coffee
MyAjaxModule = 
  ajax_get: (url) ->
  ajax_post: (url) -> 
  # .... 

Sirius.Application.run
  route = { ... }
  controller_wrapper : MyAjaxModule

# then in controller

MyController = 
  action: () ->
    # ... code 
    ajax_get(url) # instead of MyAjaxModule.ajax_get

```

Note: by default `Sirius` mix in controller `redirect` action, you might call `redirect` in any action in controller. And mix in `logger` (see in Logger section).

This is all about Routing and Controllers in Sirius Framework.