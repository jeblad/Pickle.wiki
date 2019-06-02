# Spies

All of @{Pickle.carp|`carp`}, @{Pickle.cluck|`cluck`}, @{Pickle.croak|`croak`}, and @{Pickle.confess|`confess`} are “spies”, a concept borrowed from [Perl](https://en.wikipedia.org/wiki/Perl) where it is used to mark lines in code. The functions make a report when they are reached. They can be viewed as very minimal single statement debug actions.

A spy can be added to the code under inspection, and will then do its action when execution reaches the call, or it can be injected in place of some other library code. The later is possible if there exist some reference to the library.

Spies straight out of @{Spy} will not integrate with

## Usage

Foo
