# Welcome to the CONNIE tools WIKI

The tools are divided in three main functionalities
* [simulation](#simulation)
* [image](#image)
* [catalog](#catalog)

## Simulation

The functionality of generating an simulated `fits` image are organized in the `Simulation.py` file.
This tool is called using
```sh
$ ./simulation
```

The suboptions are
* [image](#image-suboption)
* [folder](#folder-suboption)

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

* [header](#header-suboption)
* [analyse](#analyse-suboption)
* [simulate](#simulation-suboption)

## Catalog

```sh
$ ./catalog
```

* [status](#status-suboption)
* [histogram](#histogram-suboption)
* [scatter](#scatter-suboption)
* [extract](#extract-suboption)
* [match](#match-suboption)
* [simulate](#simulate-suboption)

### `status` suboption

Prints the names of the trees in the catalog and the names of the branches in each tree.

Arguments:
* **root_file**
input catalog file
* **-t, --tree**
select tree to print
* **--branches**
print branch  values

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

### `scatter` suboption

* **root_file**
input catalog, _e.g._, `/share/storage2/connie/DAna/Catalogs/hpixP_*_3165_*.root`. Wildcards are supported and only the first matched path will be used.
* **--branch-selections**
if three arguments are given, it sets the first to be the branch to be used as the 
* **--global-selection**
string of selection to be used for all branches
* **--runID-range**
runID range to speedup catalog access (default: `None`)
* **--x-range**
range of the x-axis associated with the first given branch, _e.g._ '-10./5' '10./5'
* **--y-range**
range of the y-axis associated with the second given branch
* **--c-range
range of the color-axis associated with the third given branch ─ if 4 argumentas are given for the **--branch-selections** option
    p.add_argument('-o', '--output', type=str, default=argparse.SUPPRESS, help = 'output to file' )
    p.add_argument('--pdf', action='store_true', default=argparse.SUPPRESS, help = 'output to pdf' )
    p.add_argument('--png', action='store_true', default=argparse.SUPPRESS, help = 'output to png' )

### `extract` suboption

### `match` suboption

### `simulation` suboption
