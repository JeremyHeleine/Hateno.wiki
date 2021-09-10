The way a simulation should be described is common to all Hateno's components. We detail here how to do.

## Basic description

The description of a simulation consists in an object with at least two keys: `folder` and `settings`. The former is the path to the simulation: either where it can be found to be added or where it should be extracted. The latter is the list of the settings defining the simulation, organized by sets.

```json
{
	"folder": "path/to/the/simulation",
	"settings": {
		"settings_set_1": {
			"setting1": 1,
			"setting2": "value"
		},
		"settings_set_2": {}
	}
}
```

Hateno will then "fill the blank". That means that all settings sets that are not specified in the description but are set to required in the configuration file will be added, with their settings set to their default values.

In the settings sets that are specified, the settings that are not present will be added with their default values. In the above example, all the settings of `settings_set_2` will have their default values. It is useful to add a non required settings set.

## Multiple instances of a set

It is possible to have multiple instances of a set, using a list, as the example below shows.

```json
{
	"folder": "multiple/instances",
	"settings": {
		"circle": [
			{
				"x": 1,
				"y": 0.5,
				"r": 0.1
			},
			{
				"x": 0,
				"y": 0.2,
				"r": 1
			}
		]
	}
}
```

## Settings tags

The settings tags described in [Configuration](https://github.com/JeremyHeleine/Hateno/wiki/Configuration#settings-tags) are also available in the description of a simulation. You can then use the value of any other setting, but there is more to know about settings tags.

In the case the name of a setting is shared by two (or more) settings sets, there is a way to indicate which one we want, by using the syntax `{setting:setting_set.setting_name}`. See the example below (which shows only the `settings` object) for a practical use.

```json
{
	"circle": {
		"x": 0,
		"y": 0,
		"r": 1
	},
	"ellipse": {
		"x": "{setting:circle.x}",
		"y": "{setting:circle.y}",
		"rx": 2,
		"ry": 1
	}
}
```

There is also a way to precise the index of the settings set in the case multiple instances are used: `{setting:setting_set[index].setting_name}`.

```json
{
	"circle": [
		{
			"x": 0,
			"y": 0,
			"r": 0.5
		},
		{
			"x": "{setting:circle[0].x}",
			"y": "{setting:circle[0].y}",
			"r": 1
		}
	]
}
```

## Operations

In [Configuration](https://github.com/JeremyHeleine/Hateno/wiki/Configuration#basic-operations), basic operations are also described, and they are available in the description of a simulation too. As in the configuration file, everything between two parentheses will be evaluated.

```json
{
	"circle": [
		{
			"x": 0,
			"y": 0,
			"r": 0.5
		},
		{
			"x": "{setting:circle[0].x}",
			"y": "{setting:circle[0].y}",
			"r": "((2 * {setting:circle[0].r}))"
		}
	]
}
```

Note that not everything is allowed in an evaluated string. Numbers, strings, booleans, lists can be used, as well as arithmetic and boolean operators. Some mathematical functions can also be used (`cos`, `sin`, `tan`, `sqrt`, `abs`).

## Multiple simulations

We can describe multiple simulations in the same JSON file. We can simply use a list, each item being an object with the keys presented in the previous sections.

```json
[
	{
		"folder": "simulation1",
		"settings": {...}
	},
	{
		"folder": "simulation2",
		"settings": {...}
	}
	,
	...
]
```

## Generating the descriptions

In most cases, JSON files are not the only option to store the descriptions of the simulations. These descriptions can also be generated with a Python script, if this one defines a function called `generate()` that returns the description (either one simulation or a list of several simulations).

```python
import os

def generate():
	return [
		{
			'folder': os.path.join('simulations', f'x_{x}'),
			'settings': {
				'circle': {
					'x': x
				}
			}
		}
		for x in [0, 0.1, 0.5]
	]
```
