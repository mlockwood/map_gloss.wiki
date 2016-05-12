## Purpose

Gloss mapping requires managing several languages from many datasets. File path parsing effectively replaces long portions of path that are likely to be the same by use of a lookup. This reduces the redundancy of hand creating many file path names within a dataset and allows all sharing the same path to be moved in the event of a change in directory location.

## Syntax

Any portion of a path contained in {{ }} will be treated as a variable to be parsed and replaced by the actual path. An example is below:

	ang,{{dev1}}/ang/testsuite-enriched.xml

The 3 characters before the comma in this case indicate that the ISO 639-3 code for the language is `ang`. The {{dev1}} in the path will be replaced by whatever is passed to the function.


## Example

Calling `load_datasets(data_path, var_paths={'dev1':'/home/user/aggregation/data})` would replace the {{dev1}} with `/home/user/aggregation/data` so that the full path becomes `/home/user/aggregation/data/ang/testsuite-enriched.xml`.

In map_gloss this occurs for loading datasets for training, testing, and deploying the model as well as in the inference procedure for loading choices files.
