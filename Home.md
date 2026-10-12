Welcome to the JsonedOldObsidian wiki!

Jsoned Old Obsidian is a mod that adds custom conversions when a fluid flows onto a block with another fluid adjacent. It is similar to the old redstone-to-obsidian bug.


## Configuration
There are three ways to configure the conversions: 
- JSON (explained here)
- [CraftTweaker API](#crafttweaker-api)
- [Native API/GroovyScript](#native-api)

The configuration is located in the oldobsidian folder, which should contain .json files detailing the recipes. These files should look like this :

```json
[
	{
		"liquid1": "minecraft:flowing_lava",
		"liquid2": [
			"minecraft:flowing_water",
			"minecraft:water"
		],
		"dust": "ore:dustRedstone",
		"result": "minecraft:obsidian"
	}
]
```
The surrounding `[]` are optional and allow for multiple recipes to be declared in the same file.

You can reload all conversions form json by running the command `/jsonedoldobsidian:conversion_reload`

As you can see, it contains 4 arguments :
- liquid1 : A [matcher](https://github.com/roidrole/JsonedOldObsidian/wiki#matchers) matching the liquid flowing on the block
- dust : A [matcher](https://github.com/roidrole/JsonedOldObsidian/wiki#matchers) for the dust
- liquid2 : A [matcher](https://github.com/roidrole/JsonedOldObsidian/wiki#matchers) for any fluid surrounding the block
- Result : A block ID, optionally followed by `:meta`, replace meta with an int


## Matchers
Matchers are data structure which can match to an IBlockState. Here is a list of default types :
- CollectionMatcher : If the matcher is an array, it will match the blockstate if any matcher it contains matches (logical OR).
- StateMatcher : The most basic matcher. If the matcher is a valid block registry name, this matcher will return true if the blockState matches its block. It also supports setting metadata with `:meta`.
- OreMatcher : If the matcher starts with `ore:`, an IBlockState will only match if its associated pickBlock has the oredict specified after `ore:`. Example : `ore:dustRedstone`.
- RegExMatcher : Converts the IBlockState to its registryName, appends its meta as `:meta` and compares it to the provided regular expression.
- TrueMatchers : if the matcher is simply `true` (without ""), it will match any blockstate.

## Conversion evaluation
Whenever a block update occurs (NeighborNotifyEvent), the mod will try to find a liquid1 matching the block causing the block update (this doesn't have to be a fluid!). Do note that, at this point, ConversionMatchers have been separated in their constituent Matchers. It scans (with hasing) registered liquid1 matchers in the following order (intra-type order not specified) : 
- StateMatcher
- BlockMatcher
- OreMatcher
- RegExMatcher, CustomMatcher, TrueMatcher, in no particular order

Whenever the mod finds a match, it gets the related Conversions, it iterates through `event.notifiedSides` to find a match for `dust`, then through all 6 orientations to find a match for `liquid2`. Whenever these three are matched, the mod changes the blockstate at the dust's blockPos for `result`

## Native API
### Custom Matchers
If you want to add custom matchers (loading them via JSON is not yet implemented, use GroovyScript), you'll have to implement IBlockStateMatcher

To use it, create a new ConversionDescription and call `ConversionParser.add` with it as argument

Keep in mind that the mod implements hashing for liquid1 when the matcher is any non-regex vanilla matcher. If liquid1 is a custom matcher, it will be fully evaluated every NeighborNotifyEvent, and everything that implies for performance.

### Custom Conversion behavior
If custom matchers don't satisfy you, you can implement IConversion. Do note that liquid1 *can* be a `TrueMatcher` (TrueMatcher.INSTANCE) and do the handling in `checkAndPerformConversion`. If `checkAndPerformConversion` returns true, the mod will stop checking for other conversions.

Here, you're basically listening to NeighborNotifyEvent, with all the performance implications this has. The only difference is that it can benefit from liquid1 hashing (if liquid1 is an OreDictMatcher, BlockMatcher or StateMatcher).

You can register your custom conversion with ConversionSet.add(IConversion) or ConversionSet.addAll(Collection\<IConversion\>)

## CraftTweaker API
If you're using CraftTweaker, since using native method access can be a pain, the following ZenClasses and ZenMethods are registered.

Note that if you have ZenUtils, everything can be reloaded safely. The JSON conversions will also be reloaded on callin `/ct reload`.


The core of the API is `mods.oldobsidian.OldObsidian`. This is where you can register your conversions.

| Method        | Arguments                                                                                   | Description                                                                                    |
|---------------|---------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| addConversion | fluid1 as StateMatcher, dust as StateMatcher, fluid2 as StateMatcher, output as IBlockState | Registeres a conversion. Functionally equivalent to the JSON API, but might be more convenient |

`StateMatcher` is a custom class of path `mods.oldobsidian.StateMatcher`. You can get them by calling `StateMatcher.from` with any of the following argument types:

| Type                          | Description                                                                                          |
|-------------------------------|------------------------------------------------------------------------------------------------------|
| IBlockDefinition              | Matches any block with this definition                                                               |
| StateMatcher[]                | Matches a BlockState matching ANY of these matchers                                                  |
| IOreDictEntry                 | Performs an oredict check on the picked block                                                        |
| String                        | Will stringyfy the blockstate in domain:namespace:meta format and pass it through the supplied RegEx |
| IBlockState                   | Will match only this blockstate                                                                      |
| function(IBlockState) as bool | Executes the supplied function                                                                       |

If you need access to the TrueMatcher (matcher that matches anything), you can get it from `StateMatcher.getTrueMatcher()`