The manager is one of Hateno's main components. As its name suggests, it is in charge of managing the simulations: it adds and deletes simulations from the database and it is able to extract them in given directories. We describe here how to use it through the command line.

In the following, all the command lines must be launched from a directory managed by Hateno (i.e. containing a `.hateno` folder with a valid configuration file, or having a parent with such a subfolder).

## Adding simulations

Assume we have the output of a simulation in a folder and we want to store it in the database. First [describe it](https://github.com/JeremyHeleine/Hateno/wiki/Simulation), in either a JSON or Python file. The `folder` key should be the path to the simulation's folder, relatively to the directory you will run the command from. Then, use the path to this file in the `add` command of the manager.

```bash
hateno manager add simulation.json
```

Before actually adding the simulation to the database, Hateno will run the checks defined in [the `output` key of the configuration file](https://github.com/JeremyHeleine/Hateno/wiki/Configuration#output-of-the-program). If at least one check fails, the simulation will not be added. Otherwise, the full folder will be compressed into a `.tar.bz2` archive (stored in the `simulations` subfolder of the `.hateno` configuration folder). The original folder is then deleted.

Note that several simulations can be added with a single command line. The file passed as argument can indeed contain a list of descriptions.

## Extracting simulations

The extraction of simulations from the database is similar to the addition. First, describe the simulations you want in a file (either JSON or Python). The `folder` key should be the path to the folder to create that will contain the simulation's files, relatively to the directory you will run the following command from.

```bash
hateno manager extract simulation.json
```

The described simulations will be extracted to the given folders. In each folder, Hateno will add a `settings.json` file containing the full list of the settings' values.

Note that the simulations won't be deleted from the database, which allows you to extract them in different places without having to generate them several times.

## Deleting simulations

As for the other actions, the first step to delete simulations is to describe them in a file. The `folder` key can here be anything, as it won't be used.

```bash
hateno manager delete simulation.json
```

The listed simulations will then be deleted from the database. Be careful, as this action cannot be undone.

## Updating the database

In some cases, it can be necessary to update the database. For example, if you add a new setting in the configuration file, Hateno won't be able to retrieve the simulations that were previously added, as it will use this new setting that simply does not exist in these simulations' descriptions. In such cases, use the `update` command.

```bash
hateno update
```

The settings of all simulations in the database will be updated: the settings that were defined will keep their values, while the new settings will be added with their default values.

## Clearing the database

If you want to delete all the simulations stored in the database, there is a simpler way than describing all of them in a file and call `delete`. You can call the `clear` command.

```bash
hateno clear
```

You will be asked to confirm whether or not you want to delete all the simulations. Enter `y` to confirm, and `n` to cancel the operation. Be careful: clearing the database is an action that cannot be undone.
