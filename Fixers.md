Before using them in either the simulations management or the generation of command lines, the values of the settings can be "fixed". That means that they can be changed if needed, through functions that are called fixers.

A good example to show the usefulness of this feature is the identification of settings that admit floating numbers as values. Assume that you have a simulation stored in the database with a setting valued as `1`. Now you want to extract this simulation, maybe among others, so you ask the manager via a Python script that generates the values. In such a case, it can happen that the asked value will be `1.0`. As Hateno strictly checks the equality of the values, `1.0` is considered different than `1`, so the manager will tell you that the simulation does not exist. Fixers are the solution to this issue.

## Apply fixers

The fixers to apply are listed in [the main configuration file `hateno.conf`](https://github.com/JeremyHeleine/Hateno/wiki/Configuration). More precisely, you can use the key `fixers` to indicate the list of fixers you want to apply for all your settings.

Each item of this list is either a string, containing the name of the fixer, or a list. In the case of a list, the first element must be the name of the fixer. Then, we find arguments to pass to the fixer.

```json
{
	"fixers": [
		"firstFixer",
		["secondFixer", "value1", 2],
		...
	]
}
```

Note that the order is important, as the fixers will be called one after the other, in the order they are listed here. The original value of the setting is passed to the first fixer, which itself returns the changed value, which is passed to the second fixer, and so on.

## Default fixers

### Floats to integers

There are currently four fixers available by default. We begin the list with the solution to the problem raised above: the fixer `intFloats`. It does not accept any arguments, and its role is to automatically convert into integers floating numbers that should be (e.g. `1.0` or `0.0`). If the value is something else than a float, nothing happens.

### Rounding numbers

The fixer `round` allows you to round numbers to a precision given as argument. In the example below, we ask Hateno to round all numbers with a precision of 5 digits.

```json
{
	"fixers": [
		["round", 5]
	]
}
```

### Sorting lists

In the case of settings that admits lists as values, it can be useful to automatically sort them. This way, the values `[1, 2, 3]` and `[2, 1, 3]` will be considered the same. The lists are sorted with the fixer `sortlist`.

### Strings from lists

Sometimes, it can be more convenient to use lists in the description of the simulations, but the command lines except strings. To convert lists to strings, use the fixer `list2str`. It admits an optional argument: the separator to use between each value. By default, it is set to `, `. The following two examples are equivalent.

```json
{
	"fixers": [
		"list2str"
	]
}
```

```json
{
	"fixers": [
		["list2str", ", "]
	]
}
```

## Apply fixers to given settings

The global key `fixers` lists the fixers to apply to all settings. If you need to be more precise and want to apply some fixers to specific settings only, the `fixers` key is also available in the description of a setting.

```json
{
	"name": "a-number",
	"default": 1,
	"fixers": ["intFloats"]
}
```

This key can also be used in the description of a set: in this case, the fixers will be applied to all settings in the set.

## Custom fixers

If you have specific needs that are not covered by the default fixers, you can define your own. To do that, create the file `.hateno/fixers.py`. You can define whatever you want in this file, but only functions with name prefixed by `fixer_` will be considered as a fixer. Such a function must admit one argument, the value of the setting, and must return the changed value. Additional arguments can be defined as usual. In the example below, Hateno will make available a new fixer with name `squared`.

```python
def fixer_squared(value):
	if isinstance(value, (int, float)):
		return value * value

	return value
```
