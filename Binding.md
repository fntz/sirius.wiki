or **Materialization**

Sirius has support of the next types of binding: 

1. Model to View 
2. View to Model
3. View to View
4. View to Function
5. Model to Function

Sirius provide a DSL for creating binding between two sides. Let's check each of them:

### Model to View

We want to reflect changes in a Model to some View. Usually after response from our server we want to do that.
Of course sometimes values of our request to a server are not valid, and in this case we want to return validation errors also.

```coffee
class MyModel extends Sirius.BaseModel
  @attrs: ["name"]
  @validate:
    name:
      length: min: 3, max: 10

```
and our html-document

```html
<div id="model2view">
    <div class="model-name"></div>
    <div class="model-errors"></div>
</div>

```

okey with it

after that we should define our flow: how to map attributes in the Model to the View? For that goal, `Sirius` has the Materializer class, which describes all types of transformations: 

```
Sirius.Materializer.build(model, view)
  .field((b) -> b.name) # I can pass function with object which describes all attributes + all validators
    .to((v) -> v.zoom(".model-name")) # pass function or pass directly selector as: '.model-name' or a View: new Sirius.View(".model-name")
  .field((b) -> b.errors.name.length) # errors from validation 
    .to((v) -> v.zoom(".model-errors"))
    .transform((x) -> "errors are: #{x}")     # transform value as you want
  .run()                                      # run transformation    
```

after that if we enter some not valid values as: "12" we will get: errors are: Required length in range [0..Infinity], given: 2". or valid value will be reflected if we put correct name.










   
 


