# Adapt

The @{Adapt} class (`subject`, `expect`) defines an [assertion definition language](https://en.wikipedia.org/wiki/Assertion_definition_language) used in Pickle, which provides methods that are easy to use and fast to declare as long as the tests has a clearly defined structure. That is, it is a “pickle”.

Tests can be described as series of [premises](https://en.wikipedia.org/wiki/Premise), that must evaluate to a true state. The outcome of a test can be viewed as a sequence of statements that are conjoined together. Because of the [logical conjunction](https://en.wikipedia.org/wiki/Logical_conjunction), the first [falsy](https://en.wiktionary.org/wiki/falsy) in the sequence will then imply that any further tests can be dismissed. This is the default case.

In some cases it is only necessary that one of a few tests has a true state. Because of the [logical disjunction](https://en.wikipedia.org/wiki/Logical_disjunction), the first [truthy](https://en.wiktionary.org/wiki/truthy) in the sequence will then imply that any further tests can be dismissed.

*NOTE*: It is not clear how the [logical connectives](https://en.wikipedia.org/wiki/Logical_connective) should be set, and if a full description (statement, declaration) of the graph is necessary.

The @{Frame} class (`describe`, `context`, `it`) will put data on a @{Stack} called `subject`, with last frame on top. This will then be available to `expect` for inspection.

*NOTE*: This method of cross-referencing the Adapt instances could be dropped in favor of simply accessing the `subject`, leaving `expect` for other out-of-order tests.

## Usage

Present call works like the following

```lua
subject( 'foo' ) -- call as part of frame setup
-- some processing
-- ⋮
-- more processing
expect( 'string' ):first():asType():toBeSame()
```

The cross-referencing makes the use very opaque, but as most of its use is hidden it does not matter too much.

*NOTE*: Corrected call would be like the following

```lua
subject( obj ) -- call as part of frame setup
-- some processing
-- ⋮
-- more processing
subject:first():asType():toBeSame( 'string' )
```

## Methods

An Adapt instance will typically store a set of objects for later retrieval and test. To load a test instance onto the stack use the table call form, that is `subject( ... )`. This will store whatever provided on the stack for later retrieval. Those values can be further conditioned and processed with three types of operations; pick a value, transform the value, and evaluate a conditional on the value. The final value is then used for the final outcome of a single premise.

### Pick value

- @{Adapt:first} – Pick the first item.
- @{Adapt:second} – Pick the second item.
- @{Adapt:third} – Pick the third item.
- @{Adapt:fourth} – Pick the fourth item.
- @{Adapt:fifth} – Pick the fifth item.
- @{Adapt:sixth} – Pick the sixth item.
- @{Adapt:seventh} – Pick the seventh item.
- @{Adapt:eight} – Pick the eight item.
- @{Adapt:ninth} – Pick the ninth item.
- @{Adapt:tenth} – Pick the tenth item.
- @{Adapt:eleventh} – Pick the eleventh item.
- @{Adapt:twelfth} – Pick the twelfth item.

### Transform value

- @{Adapt:asType} – Transform to type name.<br>Aliases: `type`
- @{Adapt:asUpper} – Transform to upper case character.<br>Aliases: `upper`, `asUC`, `uc`
- @{Adapt:asLower} – Transform to lower case character.<br>Aliases: `lower`, `asLC`, `lc`
- @{Adapt:asUpperFirst} – Transform first character to upper case.<br>Aliases: `upperfirst`, `asUCFirst`, `asUCfirst`, `ucfirst`
- @{Adapt:asLowerFirst} – Transform first character to lower case.<br>Aliases: `lowerfirst`, `asLCFirst`, `asLCfirst`, `lcfirst`
- @{Adapt:asReverse} – Transform to reversed character sequence.<br>Aliases: `reverse`
- @{Adapt:asUUpper} – Transform to upper case code point.<br>Aliases: `uupper`, `asUUC`, `uuc`
- @{Adapt:asULower} – Transform to lower case code point.<br>Aliases: `ulower`, `asULC`, `ulc`
- @{Adapt:asUUpperFirst} – Transform first code point to upper case.<br>Aliases: `uupperfirst`, `asUUCFirst`, `asUUCfirst`, `uucfirst`
- @{Adapt:asULowerFirst} – Transform first code point to lower case.<br>Aliases: `ulowerfirst`, `asULCFirst`, `asULCfirst`, `ulcfirst`
- @{Adapt:asUNFC} – Transform to Unicode Normalized Form C.<br>Aliases: `unfc`, `uNFC`, `nfc`
- @{Adapt:asUNFD} – Transform to Unicode Normalized Form D.<br>Aliases: `unfd`, `uNFD`, `nfd`
- @{Adapt:asNumber} – Transform to number.<br>Aliases: `number`, `asNum`, `num`
- @{Adapt:asString} – Transform to string.<br>Aliases: `string`, `asStr`, `str`
- @{Adapt:asFloor} – Transform to floor of number.<br>Aliases: `floor`
- @{Adapt:asCeil} – Transform to ceil of number.<br>Aliases: `ceil`
- @{Adapt:asRound} – Transform to rounded number.<br>Aliases: `round`
- @{Adapt:asInteger} – Transform to integer part of number.<br>Aliases: `integer`, `asInt`, `int`
- @{Adapt:asFraction} – Transform to fraction part of number.<br>Aliases: `fraction`, `asFrac`, `frac`

### Conditional

- @{Adapt:toBeEqual} – Compare as equal.<br>Aliases: `equal`, `isEqual`, `ifEqual`
- @{Adapt:toBeBooleanEqual} – Compare as boolean equal.<br>Aliases: `booleanequal`, `isBooleanEqual`, `ifBooleanEqual`
- @{Adapt:toBeStrictEqual} – Compare as strict equal.<br>Aliases: `strictequal`, `isStrictEqual`, `ifStrictEqual`
- @{Adapt:toBeSame} – Compare as the same.<br>Aliases: `same`, `isSame`, `ifSame`
- @{Adapt:toBeDeepEqual} – Compare as deep equal.<br>Aliases: `deepequal`, `isDeepEqual`, `ifDeepEqual`
- @{Adapt:toBeContained} – Compare as contained within.<br>Aliases: `contained`, `isContained`, `ifContained`
- @{Adapt:toBeLesserThan} – Compare as lesser than.<br>Aliases: `lesser`, `lt`, `toBeLesser`, `toBeLT`, `isLesser`, `isLT`, `ifLesser`, `ifLT`
- @{Adapt:toBeGreaterThan} – Compare as greater than.<br>Aliases: `greater`, `gt`, `toBeGreater`, `toBeGT`, `isGreater`, `isGT`, `ifGreater`, `ifGT`
- @{Adapt:toBeLesserOrEqual} – Compare as lesser or equal.<br>Aliases: `lesserOrEqual`, `le`, `toBeLE`, `isLesserOrEqual`, `isLE`, `ifLesserOrEqual`, `ifLE`
- @{Adapt:toBeGreaterOrEqual} – Compare as greater or equal.<br>Aliases: `greaterOrEqual`, `ge`, `toBeGE`, `isGreaterOrEqual`, `isGE`, `ifGreaterOrEqual`, `ifGE`
- @{Adapt:toBeMatch} – Compare as a pattern match.<br>Aliases: `match`, `isMatch`, `ifMatch`
- @{Adapt:toBeUMatch} – Compare as a Unicode pattern match.<br>Aliases: `umatch`, `isUMatch`, `ifUMatch`
