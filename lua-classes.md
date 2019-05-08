# Lua classes

The classes used in this project use a base structure as defined in the [Object Orientation Tutorial](http://lua-users.org/wiki/ObjectOrientationTutorial) at the [lua-users wiki](http://lua-users.org/wiki/). There are three different variations on this theme; base classes and derived classes which are quite similar to the class structure described in the section of “Inheritance”, and an inheritance-less design which are similar to the class structure described in the section “Simple metatable-based class”.

The only place where closure is used to keep state is during initial setup, in [Pickle.lua](../modules/Pickle.html), where state would otherwise be lost. That is although a module and not a class.

## Class creation

New instances are created from a method `create()` that can be called on loaded modules and on preexisting instances. (TODO: Cleanup from previous function-like creation is not yet done.) Specialization of the newly created instance is done in an `_init()` method called immediately after creation.

## Method lookup

To make virtual methods work properly the metamethod `__index()` is used instead of tables. This is just a plain redirect and is similar in all classes. It will also avoid problems otherwise created by memory loops in the lua environment.
