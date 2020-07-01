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
* [display](#display-suboption)
* [simulate](#simulation-suboption)

### `header` suboption

Prints the header fields and values of a `fits` file

Arguments:
* **input_file**
`fits` file input
* **--indices**
HDU indices to be used
* **--include**
header fields to be shown
* **--exclude**
header fields not to be shown

### `analyse` suboption


### `display` suboption

Arguments:
* **input_file**
`fits` file input
* **--ohdu**
OHDU to be displayed
* **--E-span**
energy range to be shown in the plot
* **--plot**
type of plot to be shown. Types are `image` (default) which shows x, y and E as color map; `proj` projects the image along the **--axis** axis, with E as the y-axis; `spectrum` projects in both x- and y-dimensions of the image and plots a histogram of E.
    
geometry options:
* **--x-range**
range in x
* **--y-range**
range in y
* **--side**
amplifier to be shown: '0' for the left (active) amplifier and '1' for the right (idle) amplifier. Default shows both amplifiers if present.
* **--section**
select section to be displayed. Sections are `data` (or `ac`) displays the physical active area; `bias` (or `os`) displays the overscan region. Defaults to show the whole image.
* **--trim**
trims the first 10 columns of the active image
* **--half**
displays the right half of the active image ─ to avoid the first columns that have a strong modulation

correction options:
* **--remove**
set all energies above the given value in ADUs to NaN
* **--global-bias**
subtract the mean of the whole image ─ after side selection
* **--correct-side**
subtracts the left side from the right side ─ naive time-correlated noise subtraction
        
projection options:
* **--axis**
axis to project the image
* **--dev**
display deviations instead of the mean which is the default
* **--no-max**
suppress the max values
* **--no-min**
suppress the min values
* **--no-mean**
suppress the mean values
* **--no-center**
suppress the center values ─ from the full width at maximum height computation
* **--no-median**
suppress the median values
* **--smooth**
smoothen the median and mean lines
    
spectrum options
* **--binsize**
bin size for the histogram

### `simulate` suboption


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
* **--c-range**
range of the color-axis associated with the third given branch ─ if 4 argumentas are given for the **--branch-selections** option
* **-o, --output**
basename for outputs
* **--pdf** and **--png**
saves a `pdf` or `png` output using the **--output** basename. If the basename is `''` uses the catalog name as basename.


### `extract` suboption

* **basename**
basename used for outputs
* **fits_files**
path to the fits file for extraction
* **-t, --threshold**
threshold energy in ADU to be used for extraction. Pixels with energy not under this value are clustered.
* **-b, --border**
integer that determines the number of neighboring pixels to be included in the clustering.
* **--ohdu**
list of HDUs to be extracted (default: range(2,16) )
* **--exclude**
list of HDUs _not_ to be extracted (default: 11 12 14)
* **--verbose**
prints extra information of the run

### `match` suboption

Matches the x and y positions from a simulation `csv` with the xPix and yPix up to level 1 in a `root` catalog.
If a x and y positions matches an occupied xPix and yPix, it assigns the simulated depth, charge, energy, sigma (from the diffusion function in the `csv` file) and the id_code ('1' for the randomly generated, '2' for multiple matches for the same event, '10', '11' and '12' for simulated Si, Cu and second Cu fluorescences energy values). 

* **basename**
basename of the simulation `csv` file generated with the `simulation` code
* **catalog**
name of the catalog with the extracted hits where the matched information will be added
* **-v, --verbose**
prints extra information of the run


### `simulation` suboption

Simulates multiple images with the previously mentioned simulation options, extracts and matches the simulated events with the extract hits.
This is performed for differente extraction thresholds over the same simulated images.

* **basename**
a folder will be generated with this name and the basename will be used for the outputs that will be placed inside this folder
* **-v, --verbose**
prints extra information of the run
* **-t, --threshold**
list of energy values in ADUs for the extraction (default: 60 50 40 30)
* **-b, --border**
extra neighboring pixels to be included in the clusters
* **--number-of-images**
number of simulations to be generated. The same simulations will be extracted for the different thresholds given

the same options for the `simulation image` apply. 
