## Overview
This page will discuss the main Map Gloss function `process_models` found within map_gloss/gloss/model.py which handles every aspect of the Map Gloss methodology including inference and evaluation.

Note that if the user chooses to run Map Gloss from command line they will need to make sure that their PYTHONPATH has their path to map_gloss included so importing scripts can function properly. Alternatively some IDEs can resolve the PYTHONPATH on behalf of the user.

The argument structure for `process_models` is presented here:

```python
def process_models(dataset_file, model_file, out_path=None, eval_gloss=False, gold_standard_file=None,
                   lexicon_file=None, infer=False, eval_infer=False):
```

## Required Files
Map Gloss expects that the user has their own dataset and model files. For detailed information on how to create these files consult [[Dataset File|Dataset File]] and [[Model File|Model File]]. When calling `process_models` use the path to each of these files; Map Gloss will then load them on its own.

## Optional Files
If the user has run Map Gloss before and needed to annotate their own gold standard then Map Gloss will have output a gold_standard.json file and a lexicon.json file. By default these will be output within Map Gloss internally and the user does not need to do anything. However if the user wants to store a copy elsewhere such as with their dataset and model files then they need to point the gold_standard_file and lexicon_file arguments to this location. Map Gloss will load both the internal files and the user defined files. New annotations will go to the user defined files.

## Other Arguments
The out_path is the path for all outputs and reports. If no out_path is provided then no matter what the user puts all optional variables will default to False.

Eval_gloss determines whether or not the model will evaluate the test vector results. This requires a gold standard for every unique gloss which would theoretically not exist in production of AGGREGATION choices. Infer determines whether choices files will be developed from the Map Gloss results. Eval_infer determines whether the inference is evaluated. This requires gold standard choices files and currently only works when the `"agg"` method is selected for datasets.