Welcome to the JsonedOldObsidian wiki!

Jsoned Old Obsidian is a mod that adds custom conversions when a fluid flows onto a block with another fluid adjacent. It is similar to the old redstone-to-obsidian bug.


## Configuration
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

As you can see, it contains 4 arguments :
- liquid1 : A [matcher](https://github.com/roidrole/JsonedOldObsidian/wiki#matchers) matching the liquid flowing on the block
- dust : A [matcher](https://github.com/roidrole/JsonedOldObsidian/wiki#matchers) for the dust
- liquid2 : A [matcher](https://github.com/roidrole/JsonedOldObsidian/wiki#matchers) for any fluid surrounding the block
- Result : A block ID, optionally followed by `:meta`, replace meta with an int


## Matchers
Matchers are data structure which can match to an IBlockState. Here is a list of types in order of evaluation :
- CollectionMatcher : If the matcher is an array, it will match the blockstate if any matcher it contains matches (logical OR).
- OreMatcher : If the matcher starts with `ore:`, an IBlockState will only match if its associated pickBlock has the oredict specified after `ore:`. Example : `ore:dustRedstone`.
- StateMatcher : The most basic matcher. If the matcher is a valid block registry name, this matcher will return true if the blockState matches its block. It also supports setting metadata with `:meta`.
- RegExMatcher : Converts the IBlockState to its registryName, appends its meta as `:meta` and compares it to the provided regular expression.