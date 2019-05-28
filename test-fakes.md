# Fakes

There are two types of test fakes provided; a stub function and a mock object. The stub function is a function that play back a sequence of provided values, and the the mock object does the same with addition of verifying the method call.

## Stub function

The @{Stub|stub function} is closure holding references to provided values. For each call the next set of values will be returned. The function will thus return a list of values. The values are wrapped up when the stub is made

```lua
local func = mw.pickle.stub( { 1, 'foo' }, { 2, 'bar' }, { 3, 'baz' } )
func() -- returns 1, 'foo'
func() -- returns 2, 'bar'
func() -- returns 3, 'baz'
func() -- the sequence is exhaused, and a call will rise an error
```

It is not an error in the tested code when the sequence is exhausted. It is an error from the fixture.

A stub can hold a reference to a creator function, and when called return a mock object. For example, this could be done to override the [`mw.getCurrentFrame`](https://www.mediawiki.org/wiki/Extension:Scribunto/Lua_reference_manual#mw.getCurrentFrame) and get a mock insted of the usual frame, thus making it possible to do deep code test. Such overrides must be done before the tested lib is loaded.

```lua
mw.pickle.install()
local currentFunc = stub( mock( … ) )
mw.getCurrentFrame = currentFunc
describe( …
```

Leaving a stub on a system call like that can create unexpected errors. If several code snippets call `mw.getCurrentFrame, then the sequence will ultimately go empty and the stub rise an error.

Usually the construct work quite well, as the code in debug console is completely rerun on each invocation.

## Mock object

The mock object…