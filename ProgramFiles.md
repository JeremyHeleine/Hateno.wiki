In the configuration file, there is a way to list the files needed by your program to work properly. These can be a Python script, some data files used by the command lines, or anything. The advantage to do that is to automatically send the files at the right place.

## Send the program files

Once the files are listed, they can be sent with the command `send`. There is no mandatory argument to give to this command: it will select the [default config](https://github.com/JeremyHeleine/Hateno/wiki/RemoteConfig#default-config) and send the files to the folder described in `folder.json`.

```bash
hateno send
```

If you have several configs and want to send the files to another one that the default, you can select it with the `--config` argument.

## Listing the program files

The list of the program files can be given in the `files` key of the [main configuration file](https://github.com/JeremyHeleine/Hateno/wiki/Configuration). Each item of this list is either a string or a list of two elements. If it is a string, it must be a path (either a file or a folder) needed by your program. In the case of a list, the first element is a path, and the second one is the name of the folder that should contain the files described in the path. The paths must be relative to the `hateno.conf` file and wildcards are available.

```json
{
	"files": [
		"../myscript.py",
		"../an-important-lib",
		["../data/useless-subfolder/*.json", "data"]
	]
}
```

In the example above, the file `myscript.py` will be sent to the root of the folder described in the config. The same behavior applies to the folder `an-important-lib`. All the files with extension `.json` in the folder `data/useless-subfolder` will be sent to a folder named `data`.
