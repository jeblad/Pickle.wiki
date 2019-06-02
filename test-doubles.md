# Test doubles

There are two types of [test doubles](https://en.wikipedia.org/wiki/Test_double) provided; a [stub function](https://en.wikipedia.org/wiki/Test_stub) and a [mock object](https://en.wikipedia.org/wiki/Mock_object). The stub function is a function that play back a sequence of provided values, and the mock object does the same with addition of verifying the calling method.

## Usage

Both types of test doubles are created using the same basic principle. A number of tables are collected as arguments, and when the test double are called the content is unpacked and returned as the current value.

### Stub function

The @{Stub|stub function} is a closure holding references to the provided predefined vararg list of table wrapped values. For each call the next set of values will be returned. The function can thus return a list of values, even if the most common use case is a single value. The values are wrapped up when the stub is made

```lua
local func = mw.pickle.stub( { 1, 'foo' }, { 2, 'bar' }, { 3, 'baz' } )
func() -- returns 1, 'foo'
func() -- returns 2, 'bar'
func() -- returns 3, 'baz'
func() -- the sequence is exhaused, and a call will rise an error
```

It is not an error within the *tested code* when the sequence is exhausted, it is an error within the *fixture code*.

A stub can hold a reference to a creator function, and when called return a mock object. For example, this could be done to override the [`mw.getCurrentFrame`](https://www.mediawiki.org/wiki/Extension:Scribunto/Lua_reference_manual#mw.getCurrentFrame) and get a mock insted of the usual frame, thus making it possible to do deep code test. Such overrides must be done before the tested lib is loaded.

```lua
mw.pickle.install()
local currentFunc = stub( mock( … ) )
mw.getCurrentFrame = currentFunc
describe( …
```

Leaving a stub on a system call like that can create unexpected errors. If several code snippets call `mw.getCurrentFrame`, then the sequence will ultimately go empty and the stub rise an error.

Usually the construct work quite well, as the code in debug console is completely rerun on each invocation.

### Mock object

The mock object…