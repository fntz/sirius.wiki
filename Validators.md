### Base

If you work via Rails, you should know about `validates` [method](http://guides.rubyonrails.org/active_record_validations.html)

Sirius have the same concept for validate models. 

All Validators classes in Sirius extend base class: [`Sirius.Validator`](https://github.com/fntz/sirius/blob/master/src/validators.coffee#L7) and have one property (`@msg`) and just one method `validate(value, attr)` if `validate` return `false` just set `@msg` with error.

Sirius at the current moment have the next validators:

+ length
+ exclusion
+ inclusion
+ format
+ numericality
+ presence

### How to use 

See this example

```coffee
class Model extends Sirius.BaseModel
  @attrs: ["id", "title", "description"]
  @validate :
    id:
      presence: true,
      numericality: only_integers: true
      inclusion: within: [1..10]
      validate_with:  (value) ->
        #@msg = ....
        true

    title:
      presence: true
      format: with: /^[A-Z].+/
      length: min: 3, max: 7
      exclusion: within: ["Title"]

    description:
      custom: true
      validate_with: (desc) ->
        if desc == "foo"
          true
        else
          @msg = "Description must be foo"
          false

```

### How to define own

First of all you need define validator class:

```coffee
class UrlValidator extends Sirius.Validator

  validate: (url, attrs) ->
    re = /^(http[s]?:\/\/){0,1}(www\.){0,1}[a-zA-Z0-9\.\-]+\.[a-zA-Z]{2,5}[\.]{0,1}/
    if !re.test(url)
      @msg = "Url not valid"
      false
    else
      true
```

and then register it:

```coffee
Sirius.BaseModel.register_validator("url_validator", UrlValidator)
```

just use it in model:

```coffee
class Model
  @attr: ["url"]
  @validate:
    url: url_validator : true
```

