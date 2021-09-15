The role of the generator is to convert a given list of simulations into command lines. Using a [config](https://github.com/JeremyHeleine/Hateno/wiki/RemoteConfig), it can also generates scripts in order to launch the command lines and, then, generate the simulations.

## Generate some command lines

The first step to use the generator is to [describe the simulations](https://github.com/JeremyHeleine/Hateno/wiki/Simulation) in a file (either a JSON or a Python file). Then, you can use the `generator` command to obtain the command lines that can generate the simulations.

```bash
hateno generator simulation.json
```

## Generate the scripts

If you use the argument `--output-dir` in the command `generator`, it will create the scripts following the rules of the default config and put the generated files into the folder whose path is the value of the argument.

```bash
hateno generator --output-dir scripts simulations.py
```

As indicated in the [description of the configs](https://github.com/JeremyHeleine/Hateno/wiki/RemoteConfig#selecting-a-config), you can also select another config by using the `--config` argument.
