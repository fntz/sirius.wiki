Of course for MVVM important define binding between model and view, and vice versa.
But it's very hard in aspect of javascript. Some from frameworks do available create binding in html code, i think it's bad style, and `Sirius` avoids this. 

In `Sirius` you can define binding between 

1. model to view

2. view to model

3. view to view

4. view to function 

5. model to function

Yep, you can write more code for binding definition, but it's take a profit, it's good for testing and support.

Before start: 

1. All binding draw with `transformer` (= View-Model).

2. Models have attributes (user defined properties, like `id`, `title`, and `Sirius`-defined for errors: `error.id.presence`)

3. Views have html-selectors: `.my-class`, `input[type='text']`, `input[name='title']`, etc... 


### model to view


```coffee
# html

<div id="element">
  <p></p>
</div>

model = new MyModel() # [id, title]
view = new Sirius.View("#element")

transformer = Sirius.Transformer.draw({
  "title": {
    to: 'p'
    attr: 'text'
    via: (new_value, selector, view, attribute) -> 
      view.zoom(selector).render(new_value).swap(attribute)
  }
})

model.bind(view, transformer) 

# and then in application:

model.title("new title") 

# and new html

<div id="element">
  <p>new title</p>
</div>

```

As you can see binding definition: `from model attribute` to `view selector` via `via transformer`. You do not need to define `via`, because in this example it's default method from `ToViewTransformer`. But of course you might define own method with application-specific logic.

`via` take a set of arguments:

`new_value` - it's value of `MyModel.title`

`selector` - `p` in our example

`view` - actual view

`attribute` - what is changed? `text` by default, but you can define `class`, or something else

in more simplify view:

```coffee
transformer = Sirius.Transformer.draw({
  "title": {
    to: 'p'
  }
})
```

#### model to view: errors

The same as for model attributes, but instead of attribute define path to validator: `erorrs.{attribute}.{validator-name}` -> `errors.id.presence`

```coffee
transformer = Sirius.Transformer.draw({
  "errors.id.presence": {
    to: 'p'
  }
})
```

### view to model

```coffee
# html
<div id="my-input">
  <input type="text" />
</div>

model = new MyModel() 
view = new Sirius.View("#my-input")
transformer = Sirius.Transformer.draw({
  "input": {
    to: 'title'
    from: 'text'
    via: (new_value, view, selector, from, event_target) ->
      new_value
  }
})

# and then fill input, and check

model.title() # => your input
```

`via` take the next arguments:

`new_value` - actual user input, or another changes in element

`view` - `Siris.View` (in our example for `#my-element`)

`selector` - `input`, where events occurred

`from` - `text` or another html attribute (like: `class`), which changed

`event_target` - any action on html element generate event, this is a `event.target` in our example it `input[type='text']`

### view to view

```coffee
# html

# view1 
<div id="element">
  <p></p>
</div>

# view2
<div id="my-input">
  <input type="text" />
</div>

view1 = new Sirius.View("#element")
view2 = new Sirius.View("#my-input")

transformer = Sirius.Transformer.draw({
  to: [{
    from: 'input'
    selector: 'p'
    via: (new_value, selector, view, attribute) ->
      view.zoom(selector).render(new_value).swap(attribute) 
  }]
})

view2.bind(vew1, transformer)

```

For `view` to `view` we need element where event will be occurred (`#my-element input`) and output for events `#element p`).

via take the same arguments as in `view` to `model`, where all arguments for `view1` (output).


### view to function

```coffee
view = new Sirius.View("#my-input")
transformer = Sirius.Transformer.draw({
 "input[type='text']": {
   "from": 'text'
  }
})

func = function(result, view) -> 
  console.log(result.text)

view.bind(func, transformer)

```

As you can see function take a two arguments: `result` and `view`, 

result is a complex object with event specific information, but usually it contain `text` info,

`element` - where event was occurred

`from` - `element` selector, for us -> `#my-element input`

`original` - user defined selector (in our example it's `input`)

`attribute` - if changes occurred in html attributes


### model to function

```coffee

model = new MyModel()
transformer = Sirius.Transformer.draw(['title'])
func = (attribute, new_value) ->
  console.log(attribute) # =>  model attribute: 'title' for us
  console.log(new_value) # => new value for model attribute

mode.bind(func, transformer) 

```

This is all about `Sirius` binding.


  



 





