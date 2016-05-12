## Overview

This page assumes that the script is not run from inside map_gloss but instead imported. If the `map_gloss/src/gloss/model.py` script is run directly it will assign paths itself. However, if you would like to develop your own models and load your own datasets then follow this tutorial.

## Load Datasets

The first task is to load the dataset file. For information about the dataset file refer to [[Files for Configuring Map Gloss|Files for Configuring Map Gloss]]. The function to load the dataset, `load_datasets()`, has been imported into `map_gloss/src/gloss/model.py` from `map_gloss/src/gloss/dataset.py`.

`load_datasets()` takes two parameters. The first is `data_path` which is the path to the directory in which the dataset file is stored. The second is `var_paths`, a python dictionary, which stores variable path encodings to handle the file path parse notations. If {{dev1}} is a mapping for `/home/user/aggregation/data/dev1` then `var_paths` must include a key of `dev1` and a value of `/home/user/aggregation/data/dev1`. An example is here:

    datasets = load_datasets('/home/user/aggregation/src/map_gloss/data/datasets',
                             {'dev1': '/home/user/aggregation/data/dev1',
                             {'dev2': '/home/user/aggregation/data/dev2'})