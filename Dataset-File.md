## Purpose

The dataset file provides a shorthand syntax for discovering and loading XIGT and choices files. All IGT is loaded from XIGT based XML files. Map Gloss does not load via any other method. Choices files are for evaluating the inference section of map gloss only. Choices files follow the conventions of the LinGO Grammar Matrix Customization System (the matrix can be accessed [[here|http://www.delph-in.net/matrix/customize/matrix.cgi]]). The Grammar Matrix and XIGT are components of the AGGREGATION project (visit AGGREGATION's [[website|http://depts.washington.edu/uwcl/aggregation/]]).

## Example

This the example `dataset.json` provided for Map Gloss:

```json
  [
    {
      "find_path_key": "map_gloss",
      "method": "agg",
      "name": "dev1",
      "path": "example/data/dev1"
    },
    {
      "find_path_key": "map_gloss",
      "method": "agg",
      "name": "dev2",
      "path": "example/data/dev2"
    },
    {
      "find_path_key": "map_gloss",
      "method": "agg",
      "name": "test",
      "path": "example/data/test"
    }
  ]
```