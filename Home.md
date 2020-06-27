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

### `image` suboption

This command generates a simulated image with signature
```sh
$ ./simulation image
```

Arguments:
* **basename**
obligatory argument which is used to generate output such as the `fits` image itself.
* **-N, --number-of-charges** 
number of point-like events generated (default: 0)
* **--charge-range**
range of the number of ionized electrons to be generated for at each point-like event (default: 5 200)
* **--charge-gain**
number of ADUs for each ionized electron (default: 7.25)
* **--csv**
generate a simulate report file with the information about the point-like events
* **--pdf** and **--png**
outputs an `pdf`or `png` file with the image itself


### `folder` suboption

```sh
$ ./simulation folder
```


## Image

This tool is called using
```sh
$ ./image
```

* header
* analyse
* simulate

## Catalog

```sh
$ ./catalog
```

* status
* histogram
* scatter
* extract
* match
* simulate

### `histogram` suboption

Arguments:
* **root_file**
catalog input
* **--branch-selections**
pair of branch name and selection, e.g. E1 'n0 > 1'. The branch is used to generate a histogram constrained by the selection ─ which is shown in the histogram label. Can be used multiple times to generate multiple histograms in the same image
* **--global-selections**
* **--runID-range**
* **--x-range**
* **--binsize**
* **--factor**
* **-o, --output**
* **--pdf** or **--png**