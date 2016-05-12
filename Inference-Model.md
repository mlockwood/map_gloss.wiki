## Overview

This page assumes that the script is not run from inside map_gloss but instead imported. If the `map_gloss/src/infer/model.py` script is run directly it will assign paths itself. However, if you would like to build choices files from your own models then follow this tutorial.

## Load Choices (optional)

If evaluation is to be performed then the first task is to load the choices file. For information about the dataset file refer to [[Files for Configuring Map Gloss|Files for Configuring Map Gloss]]. The function to load the dataset, `load_choices()`, has been imported into `map_gloss/src/infer/model.py` from `map_gloss/src/infer/choices.py`.

`load_choices()` takes two parameters. The first is `data_path` which is the path to the directory in which the choices file is stored. The second is `var_paths`, a python dictionary, which stores variable path encodings to handle the file path parse notations. If {{dev1}} is a mapping for `/home/user/aggregation/data/dev1` then `var_paths` must include a key of `dev1` and a value of `/home/user/aggregation/data/dev1`. An example is here:

    choices = load_choices('/home/user/aggregation/src/map_gloss/data/choices',
                           {'dev1': '/home/user/aggregation/data/dev1',
                           {'dev2': '/home/user/aggregation/data/dev2'})

## Process Inference

The final component is to call the `process_inference()` function. This function takes two parameters. The first parameter is `out_path` which is the location of where the outputs will be written and from where references will be loaded. As [[References|References]] notes, the `out_path` should always be consistent through all scripts to ensure that outputs and reports are in the same location and that other scripts within map_gloss can load them. The second parameter is to optionally put `choices` for evaluation.

    process_models('/home/user/map_gloss_out/', choices)

When the inference model has finished all choices file outputs will be located in `/home/user/map_gloss_out/`.