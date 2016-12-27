## Overview

Map Gloss could benefit from improvement to methodology in both assumptions about what is classified and how to algorithmically achieve classification. Currently map gloss produces a final set of grams for each language within each dataset. Instead map gloss should produce a classification for each individual gloss which could then be aggregated into a final set. This would allow the user to select what they need.

Sets theoretically worked well for the inference problem but current inference results are pitiful when compared against baseline. New algorithmic approaches should be adopted to improve performance.

## Gold Standard Data
If individual glosses of IGT are going to be used in the model then a new gold standard annotation will need to be developed. This will be a significant time investment. There are over 22,000 glosses in the 567 datasets alone. Not to mention that the 567 dataset could be considered incomplete (it does not contain enough instances of many grams). In order for the gold standard annotation to be defensible at this level each gloss should be reviewed by at least two individuals. There also needs to be a determination about how to track and format all of this annotation data. JSON may be one option for storage. "Crowd-reviewing" data may be a preferred approach where multiple linguistics could review select sections of data. This should be tied to XIGT files. There has been some discussion that a method exists for efficiently adding information to XIGT tiers but this needs to be further explored.

## Choices Management
There are existing tools from AGG that deal with managing choices files. I spent about 7-8 hours trying to sort through them for use in the original inference procedure that outputs and evaluates choices files. Eventually I settled on building my own tools because the AGG tools are very opaque and do not read like an API or python package. Moving forward I feel like an integration is important. There should be some script that (1) take a data structure and convert it to a choices file, (2) read a choices file into a data structure, and (3) evaluate choices files against each other. Maybe these exist and I missed them but I searched diligently and played with code to no avail.

## Machine Learning
There is a need to explore new algorithmic approaches to the map gloss and inference problems. The two are inherently tied together. Thus far deep learning cluster based approaches are the most appealing because they can smooth away outlier mistakes while considering each individual component. The latest updates to Map Gloss have restructured it to be ready for handling this task.

## Scope of Inference
Currently the inference evaluation does not produce exactly desirable results. The model builds choices for every category while it only knows how to load tense, aspect, and mood. It also undid previous work to correct errors in gold standard files (misspellings that the gloss model was able to correct). This work needs to be put back into the model and new work needs to be done to add other choices to gold standard choices file loading. This should be very easy given the new loading paradigm.

## Tests
No tests are available for Map Gloss which is problematic given its complexity and size. Developing tests will be difficult due to the heavy I/O nature of Map Gloss but is nonetheless important.

## Outputs
Currently the `process_models` function just returns a dictionary of values. It would be helpful to add functions that would convert the tuple keys to strings for output to a JSON file, then another function would load this and convert them back to tuples. This would allow users to save their Map Gloss results without having to re-run the model. Alternatively the dictionary output could be pickled.