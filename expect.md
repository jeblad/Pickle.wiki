# Expect

This is a test-lib based on *expectations*, that is we say what the subject is expected to do. This is slightly different from the typical [assertion](https://en.wikipedia.org/wiki/Assertion_(software_development)) style testing libs. Expectations are common in several testing frameworks, but the style implemented has its own quirks to make it work in our environment.

The main difference is that an assertion says what is wrong and stops executing, but an expectation says what is right and continue execution. In addition there are some magic behind the scenes to allow the subjects and expectations to be set up for repeated testing.

It will also create way better error messages than the usual assert-style testing, and in this respect it is more like [Hamcrest](https://en.wikipedia.org/wiki/Hamcrest) frameworks.

## Core idea

There are three access functions; `subject()`, `expect()`, and `reports()`. They all act as accessors to several internal structures, but in particular the first two acts as accessors to a [Adapt.lua](https://github.com/jeblad/Pickle/blob/master/includes/LuaLibrary/lua/pure/picklelib/engine/Adapt.lua) object. The first two also has their own stacks for storing objects assigned to them. That makes it possible to keep subjects and expectations for later testing, and especially to set up partial fixtures for repeated testing.

The call `expect()` is implemented as a variation of *Adapt*, where the variation allows calling this with any argument. This variation defines a test value given as an explicit argument, and run conditions against this value. We may say this is the closest we have to a plain assertion.

This call has a twin `subject()` which is nearly identical, but it is automatically set within calls to `describe()`, `context()`, and `it()` to be the same as the *subject* argument. As the state of the *subject* argument changes, so will the outcome of the `subject()` change.

There are several ways to implement objects in Lua, but we can safely assume that most objects we want to test will be based on tables. By implementing additional accessors we can test other types of objects too, but most of the time we will be testing tables.

Assume we have a rather simple library `foo` on the form

```lua
local h = {
  bar = function() return 'baz' end
}
return h
```

This is a typical form for most libraries, and we can include it in other libraries as

```lua
local foo = require 'foo'
```

and this can be used in our test fixtures as

```lua
subject = require 'foo'
```

The form `local subject = require 'foo'` should not be used inside our tests, as this will not work as expected. This creates a local variable, while we want to assign the required lib to a pre-existing variable. Or really we want to assign the required library to a pre-existing table by use of overloaded operators.

It is also possible to set the testee as a temporal, by instead use a call syntax, like `subject( require 'foo' )`. This will place the object in a temporary store in the condition object created by the access method. 

*Note*: Testing are done on the object returned from the library, and if that object maintain a state, then it will be retained from call to call. We may say that we are testing a specific instance of the object and not the library. This can lead to bogus tests, so be careful!

In its simple form it is already ready for testing. The instance form submerges in the `subject = require 'foo'` line, and emerges in the *conditions* methods for `expect`. Because that is available through `subject` and `expect` we can add simple tests like

```lua
subject = require 'foo'
subject
  :bar() -- the 'bar' call is redirected
  :toBe( 'baz' ) -- gives true
```

or, alternatively

```lua
subject = require 'foo'
expect
  :bar() -- the 'bar' call is redirected
  :toBe( 'baz' ) -- gives true
```

or, in call-style

```
subject(require 'foo') 
  :bar() -- the 'bar' call is redirected
  :toBe( 'baz' ) -- gives true
```

The final `toBe( 'baz' )` does a little magic, it uses the opposite value of the initial access method. If the initial access method is `subject` then it sets the temporal expect, if it is `expect` then it sets the temporal subject. It will not push the value on the subject or expect stacks.

Note in particular that the following gives the same result (here the testee `'a'` is not a required library and is defined inline)

```lua
subject = 'a'
expect :toBe( 'a' ) -- gives true
expect( 'a' ) :toBeSame() -- gives true
```

this is also the same

```lua
subject = 'a'
expect = 'a'
subject :toBeSame() -- gives true
expect :toBeSame() -- gives true
```

The results from the tests are accessible through `reports`. In a Mediawiki-context the reports can be shown by calling `mw.log`

```lua
expect( 'baz' ) :toBe( 'baz' ) -- gives true
mw.log( report() ) -- gives a complete report
```

## Library

Picks and transforms are pre-processes to run before the condition (tests for similarity), which is our idea of what is a correct answer. After the tests there are additional post-processes to transform the test into our final outcome. That makes it possible to do a positive identification of a state and then negate that state, which is often easier to do than to test for the negative outcome itself.

Pre-processes can be attached to both subjects and expectations, which gives slightly different testing styles. If the chain is started by `subject` then the pre-processes attach to the subject, while if it starts with `expect` then the pre-processes attach to the expectation. It is possible to start attaching to one of them and then shift to the other one. 

### Picks

Functions and methods may return multiple values, and there are a number of methods to extract a specific value from a list of values.

A few examples on methods for picking values

```lua
expect('a', 'b', 'c') :first() -- gives 'a'
expect('a', 'b', 'c') :second() -- gives 'b'
```

*TODO*: It should be possible to give an optional type argument to the methods.

*TODO*: There should be additional `get(idx)` calls, with negative indexes counting backwards.

#### adapt:first

  :first()

Make a pick for the first element in the returned list.

#### adapt:second

  :second()

Make a pick for the second element in the returned list.

#### adapt:third

  :third()

Make a pick for the third element in the returned list.

#### adapt:fourth

  :fourth()

Make a pick for the fourth element in the returned list.

#### adapt:fifth

  :fifth()

Make a pick for the fifth element in the returned list.

#### adapt:sixth

  :sixth()

Make a pick for the sixth element in the returned list.

#### adapt:seventh

  :seventh()

Make a pick for the seventh element in the returned list.

#### adapt:eight

  :eight()

Make a pick for the eight element in the returned list.

#### adapt:ninth

  :ninth()

Make a pick for the ninth element in the returned list.

#### adapt:tenth

  :tenth()

Make a pick for the tenth element in the returned list.

#### adapt:eleventh

  :eleventh()

Make a pick for the eleventh element in the returned list.

#### adapt:twelfth

  :twelfth()

Make a pick for the twelfth element in the returned list.

### Transforms

There are methods to transform (or shift) from one form to another form. Most of them only change form and keep the same type, but some also change the type. They are more commonly called cast operators in other programming languages.

A few examples on methods for casting types between strings and numbers

  subject( '42' ) :asNumber() :toBe( 42 )
  subject( 42 ) :asString() :toBe( '42' )

*TODO*: There should be methods for casting types between strings and localized numbers and dates.

*TODO*: Add description of type and reverse.

#### adapt:asNumber

  :asNumber()

Make a transform process to get the string as number.

Aliases: *number*

#### adapt:asString

  :asString()

Make a transform process to get the number as string.

Aliases: *string*

#### adapt:asUpper

  :asUpper()

Make a transform process to get the string as upper case.

Aliases: *upper*, *asUC*, *uc*

#### adapt:asLower

  :asLower()

Make a transform process to get the string as lower case.

Aliases: *lower*, *asLC*, *lc*

#### adapt:asUpperFirst

  :asUpperFirst()

Make a transform process to get the string with first char as upper case.

Aliases: *upperfirst*, *asUCFirst*, *asUCfirst*, *ucfirst*

#### adapt:asLowerFirst

  :asLowerFirst()

Make a transform process to get the string with first char as lower case.

Aliases: *lowerfirst*, *asLCFirst*, *asLCfirst*, *lcfirst*

#### adapt:asUUpper

  :asUUpper()

Make a transform process to get the Unicode string as upper case.

Aliases: *uupper*, *asUUC*, *uuc*

#### adapt:asULower

  :asULower()

Make a transform process to get the Unicode string as lower case.

Aliases: *ulower*, *asULC*, *ulc*

#### adapt:asUUpperFirst

  :asUUpperFirst()

Make a transform process to get the Unicode string with first char as upper case.

Aliases: *uupperfirst*, *asUUCFirst*, *asUUCfirst*, *uucfirst*

#### adapt:asULowerFirst

  :asULowerFirst()

Make a transform process to get the Unicode string with first char as lower case.

Aliases: *ulowerfirst*, *asULCFirst*, *asULCfirst*, *ulcfirst*

#### adapt:asNFC

  :asNFC()

Make a transform process to get the Unicode string as Normalized Form "C".

Aliases: *nfc*

#### adapt:asNFD

  :asNFD()

Make a transform process to get the Unicode string as Normalized Form "D".

Aliases:*nfd*

#### adapt:asInteger

  :asInteger()

Make a transform process to get the integer part of the number.

Aliases: *integer*

#### adapt:asFraction

  :asFraction()

Make a transform process to get the fraction part of the number.

Aliases: *fraction*

#### adapt:asRound

  :asRound()

Make a transform process to get the rounded number.

Aliases: *round*

#### adapt:asFloor

  :asFloor()

Make a transform process to get the next lower number.

Aliases: *floor*

#### adapt:asCeil

  :asCeil()

Make a transform process to get the next higher number.

Aliases: *ceil*

### Conditions

There are methods to test for specific conditions. They can take their values from *subject* and *expect*, or given explicit values. First value masquerades as subject unless already found, while second value masquerade as expect unless already found. Found values are not counted on the argument list, so found subject would give expect as first value.

*TODO*: Verify this.
A few examples on methods for conditions

  subject = '42'
  expect :toBeEqual( '42' )
  expect( 42 ) :toBeEqual()

#### adapt:toBeEqual

  :toBeEqual()

Make a comparison process to check equality.

Aliases: *equal*, *isEqual*, *ifEqual*

#### adapt:toBeBooleanEqual

  :toBeBooleanEqual()

Make a comparison process to check boolean equality.

Aliases: *booleanequal*, *isBooleanEqual*, *ifBooleanEqual*

#### adapt:toBeStrictEqual

  :toBeStrictEqual()

Make a comparison process to check strict equality.

Aliases: *strictequal*, *isStrictEqual*, *ifStrictEqual*

#### adapt:toBeSame

  :toBeSame()

Make a comparison process to check similarity.

Aliases: *same*, *isSame*, *ifSame*

#### adapt:toBeDeepEqual

  :toBeDeepEqual()

Make a comparison process to check deep equality.

Aliases: *deepequal*, *isDeepEqual*, *ifDeepEqual*

#### adapt:toBeContained

  :toBeContained()

Make a comparison process to check if first is contained in second.

Aliases: *contained*, *isContained*, *ifContained*

#### adapt:toBeLesserThan

  :toBeLesserThan()

Make a comparison process to check if first is strict lesser than second.

Aliases: *lesser*, *lt*, *toBeLesser*, *toBeLT*, *isLesser*, *isLT*, *ifLesser*, *ifLT*

#### adapt:toBeGreaterThan

  :toBeGreaterThan()

Make a comparison process to check if first is strict greater than second.

Aliases: *greater*, *gt*, *toBeGreater*, *toBeGT*, *isGreater*, *isGT*, *ifGreater*, *ifGT*

#### adapt:toBeLesserOrEqual

  :toBeLesserOrEqual()

Make a comparison process to check if first is lesser or equal than second.

Aliases: *lesserOrEqual*, *le*, *toBeLE*, *isLesserOrEqual*, *isLE*, *ifLesserOrEqual*, *ifLE*

#### adapt:toBeGreaterOrEqual

  :toBeGreaterOrEqual()

Make a comparison process to check if first is strict greater or equal than second.

Aliases: *greaterOrEqual*, *ge*, *toBeGE*, *isGreaterOrEqual*, *isGE*, *ifGreaterOrEqual*, *ifGE*

#### adapt:toBeMatch

  :toBeMatch()

Make a comparison process to check if first is a match in second.

Aliases: *match*, *isMatch*, *ifMatch*

#### adapt:toBeUMatch

  :toBeUMatch()

Make a comparison process to check if first is an Unicode match in second.

Aliases: *umatch*, *isUMatch*, *ifUMatch*
