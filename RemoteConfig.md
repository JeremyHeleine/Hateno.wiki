In Hateno, a remote folder is a place where simulations can be generated. It can be either a folder on the same computer the simulations folder is on, or a folder on another computer for which we have an SSH access.

Several remote folders can be defined, each one being a folder in the `config` subfolder of the `.hateno` configuration folder. This folder must contain three files that we will review here.

## Creating the folder

The first step to define a new remote folder is to create its config folder. As said above, it must be a subfolder of `.hateno/config`, so this folder must be created too, if it does not exist yet. In the command line below, we create a new config called `local`, but you can use any name you want.

```bash
mkdir -p .hateno/config/local
```

## Definition of the folder

The exact place where to find the folder is defined in the `folder.json` file of our config folder. In this file, we define an object with at least two keys.

```json
{
	"host": "local",
	"hateno": "hateno"
}
```

The `host` key is the address of the computer. Here, we use the keyword `local`, which is a special value of `host`, indicating that the remote folder is actually on the same computer we launch our commands.

The `hateno` key is the path to the `hateno` executable that can be found on the remote folder. Here, it is assumed that this executable is available from the PATH environment variable so we don't need to give the full path.

There is a third key that is needed in most cases: `working_directory`, which is the path to the remote directory itself.

```json
{
	"host": "local",
	"working_directory": "/home/jeremy/Test",
	"hateno": "hateno"
}
```

If the remote folder is on a computer with an SSH access, the `host` key must be the address of the computer (the one you use when you access it). In this case, another key is mandatory: `user`, which is your user name on this remote computer.

```json
{
	"host": "192.168.1.1",
	"user": "jeremy",
	"working_directory": "Test",
	"hateno": "/path/to/hateno"
}
```

In some cases, SSH gates are needed. It is possible to define such a gate, with the `gate` key.

```json
{
	"host": "my.server.com",
	"user": "jeremy",
	"gate": {
		"host": "my.gate.com",
		"user": "jeremy-gate"
	},
	"working_directory": "Test",
	"hateno": "/path/to/hateno"
}
```

## Generator variables

The second file of the config folder is `generator.json`. It defines some variables used by the generator to generate the scripts that will be used to create the simulations. Four variables should always be defined, and you are free to add your own if you need them.

There are two variables that are used by a job (the executable that creates the simulations): `job_directory` is the name of the folder used to store the files, and `log_filename` is the name of the log file that will be created.

Scripts are generated from skeletons. The name of the skeletons to use in this config should be given in the `skeletons` key. The value of this key is the name of a subfolder of the `skeletons` folder. See the [dedicated page about skeletons](https://github.com/JeremyHeleine/Hateno/wiki/Skeletons) to learn more about them.

Simulations can be created in parallel (the way this is achieved depends on the skeletons). Set the number of allowed parallel simulations with the key `n_job`.

```json
{
	"n_job": 5,
	"job_directory": "job",
	"log_filename": "log.json",
	"skeletons": "basic"
}
```

## Selecting a config

In the commands using a config (e.g. the maker or the generator), you can select the config you want with the option `--config`. The value of this argument is the name of a config folder.

```bash
hateno generator --config local simulations.json
```

If there is only one config defined in the configuration folder, it will always be selected by default, so you don't have to give the name for each command.

## Default config

In the case several configs are defined, you must indicate which one you want each time you launch a command. There is also a way to set one by default in the configuration file (`hateno.conf`), using the key `default_config`. Here again, the value is the name of a config folder.

```json
{
	"default_config": "local"
}
```

This config will then be selected by default. If you want to use another one, use the `--config` argument.
