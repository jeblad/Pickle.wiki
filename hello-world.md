# Hello World

The [module Hello World](module-hello-world) is a customary small module for familiarizing yourself with a new system. Such a module could be something like the following

```lua
local p = {}
function p.hello()
  return 'Hello'
end
return p
```

A few slightly different test sets can be made. The first one use an implicit subject, while the second use an explicit subject.

## Implicit subject

The simplest form will use implicit transfer of test subjects, that is the parent module above this one with the correct content model will be used as the test subject. If the pickle page is named as `Module:Hello World/testcase` then the module at `Module:Hello World` will be used.

This gives the absolute simplest form as the following, given that the common require is stripped off

```lua
return describe (function()
  expect :hello() :toBe("Hello")
end)
```

This form is what we use most of the time, as it nicely wraps up a few lines of template code. 

If we write out this code, with all extra statements, then it will be 

```lua
local lib = require 'Module:Hello World'
describe (lib) (function()
  expect :hello() :toBe("Hello")
end)
return result()
```

## Explicit subject

Sometimes we can't use the implicit form, and we can't even properly identify the subject. This could happen if we somehow must build the subject before it can be tested. In this case we must do an explicit transfer of test subjects, and that is usually done by a call inside a `subject` function. This function should return an instance of something that has or can be given a metatable. The `subject` is tucked away on a stack, and the top value reused whenever a frame (the `description` is a frame) lacks a subject.

This gives a form as the following

```lua
subject (function()
  return require 'Module:Hello World'
end)
describe (function()
  expect :hello() :toBe("Hello")
end)
```

This form can be further simplified into the following

```lua
describe :subject(require 'Module:Hello World') (function()
  expect :hello() :toBe("Hello")
end)
```

## Notes

* [call style](call-style) – how to make the MediaWiki linter accept the chained style
