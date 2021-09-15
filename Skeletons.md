Skeletons are used by the generator to create files able to create some simulations once executed. They are located in the `skeletons` subfolder of the `.hateno` configuration folder. Several skeletons can be defined, each one having its own folder, the name of the folder being the name of the skeleton.

## Creating the folder


The first step to define a new skeleton is to create its folder. It must be a subfolder of `.hateno/skeletons`, so this folder must be created too, if it does not exist yet. In the example below, we create a new skeleton called `basic` but feel free to use the name you want.

```bash
mkdir -p .hateno/skeletons/basic
```

## A word about the jobs

Hateno provides a tool to generate simulations: `job`. To work, two things have to be created:
* a job directory, which will contain the jobs' files,
* a file listing all the command lines that must be executed.

A job can then be launched with the following command line.

```bash
hateno job path/to/the/command/lines/file path/to/the/job/directory
```

This first job launches the first command line. When the execution is finished, it will launch the second one, and so on. Multiple jobs can be launched, at any time. You can for example launch several jobs at the same time and then they will execute the command lines in parallel, one after the other. Or you can also start by launching one job and, if it takes too much time, you can launch another job to help the first.


## The skeletons files

The generator will automatically use all the files in the skeleton's folder. The content of these files is read, and the recognized variables are replaced by their values. The variables are [the ones defined in the `generator.json` file of the config](https://github.com/JeremyHeleine/Hateno/wiki/RemoteConfig#generator-variables) (all in uppercase), plus one that is automatically defined: `$COMMAND_LINES_FILENAME` which contains the path to the file where the command lines are listed.

Basic `for` loops are available too. They begin with a line starting with `### FOR` that defines the variable and its starting/ending values. The loop is ended with `###`. See an example below.

One file is mandatory in a skeleton: `job.sh`. This is the script that, when executed, launches the jobs (or launches other scripts that launch the jobs). Below is a basic example that launches as many jobs as defined in the generator configuration.

```bash
#!/bin/sh

### FOR K FROM 1 TO $N_JOB
$HATENO job $COMMAND_LINES_FILENAME $JOB_DIRECTORY > /dev/null 2>&1 &
###
```

Other variables are automatically generated and contain the paths to the generated files. They are named following the name of the skeleton file, capitalized, prefixed by `FILE_`, with dots replaced by underscores. For example, if you need to use the path to the file `job.sh` in another file, use the variable `$FILE_JOB_SH`.
