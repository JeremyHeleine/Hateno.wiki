The names of the settings you define in Hateno is not necessarily the same as the ones used in the command lines. Indeed, if you need it, you can use the namers to rename the settings once used in the command line.

## Apply namers

To apply namers to all settings, list them in the key `namers` of [the main configuration file `hateno.conf`](https://github.com/JeremyHeleine/Hateno/wiki/Configuration). Each item of this list is either a string (the name of the namer), or a list with two elements: the namer and some arguments to pass to it.

```json
{
	"namers": [
		"firstNamer",
		["secondNamer", "value", 2, false],
		...
	]
}
```

Note that the order is important: the namers will be called in the order they are listed.

## Apply namers to given settings or sets

Most of the time, namers are applied only to specific settings or sets. The key `namers` is also available in the description of settings and sets.

```json
{
	"set": "example-set",
	"required": true,
	"namers": ["firstNamer"],
	"settings": [
		{
			"name": "example-setting",
			"default": "value",
			"namers": ["secondNamer"]
		}
	]
}
```

## Default namers

### Attach indexes

You can append (respectively prepend) the index of a setting to its name with the namer `appendLocalIndex` (respectively `prependLocalIndex`). This can be useful if you use a single setting several times and the command line needs to differentiate them.

```json
{
	"name": "mysetting",
	"namers": ["appendLocalIndex"],
	"default": 1
}
```

With the above example, if you use the setting `mysetting` several times, the index will be added to give something like:

```bash
... -mysetting-0 1 -mysetting-1 2 ...
```

This namer admits an optional parameter, which is the separator to use (by default, it is `-`).

### Prefix and suffix

You can automatically add a prefix (with the namer `prefix`) or a suffix (with `suffix`) to some settings (most of the time the settings of a given set). These namers must be used with an argument: the prefix or the suffix to add.

```json
{
	"set": "point",
	"required": true,
	"namers": [["prefix", "point-"]],
	"settings": [
		{
			"name": "x",
			"default": 0
		},
		{
			"name": "y",
			"default": 0
		}
	]
}
```

With the above example, you can use the settings by the simple denomination `x` and `y` in Hateno, and then they will have the `point-` prefix in the command lines.

```bash
... -point-x 0 -point-y 0 ...
```

## Custom namers

If you have specific needs that are not covered by the default namers, you can define your own by creating the file `.hateno/namers.py`. All functions which name starting with `namer_` will be considered a namer. Such a function must admit one argument: a dictionary containing the key `name` storing the name of the setting. It must return the new name of the setting.

```python
def namer_addUnderscore(setting):
	return setting['name'] + '_'
```
