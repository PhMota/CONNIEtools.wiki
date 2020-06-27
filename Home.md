# Welcome to the CONNIE tools WIKI

The tools are divided in three main functionalities
* simulation
* image
* catalog

## Simulation

The functionality of generating an simulated `fits` image are organized in the `Simulation.py` file.
This tool is called using
```sh
$ ./simulation
```

The suboptions are
* image
* folder

### Image suboptions

This command generates a simulated image with signature
```sh
$ ./simulation image
```

Arguments:
* **basename**
this is an obligatory argument and it is used to generate output such as the `fits` image itself.
* **-N, --number-of-events**

### Folder suboptions

```sh
$ ./simulation folder
```


## Image

This tool is called using
```sh
$ ./image
```

## Catalog

```sh
$ ./catalog
```