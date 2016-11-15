## Overview

Map gloss could benefit from improvement to methodology in both assumptions about what is classified and how to algorithmically achieve classification. Currently map gloss produces a final set of grams for each language within each dataset. Instead map gloss should produce a classification for each individual gloss which could then be aggregated into a final set. This would allow the user to select what they need.

Sets theoretically worked well for the inference problem but current inference results are pitiful when compared against baseline. New algorithmic approaches should be adopted to improve performance.

## Gold Standard Data
If individual glosses of IGT are going to be used in the model then a new gold standard annotation will need to be developed. This will be a significant time investment. There are over 22,000 glosses in the 567 datasets alone. Not to mention that the 567 dataset could be considered incomplete (it does not contain enough instances of many grams). In order for the gold standard annotation to be defensible at this level each gloss should be reviewed by at least two individuals. There also needs to be a determination about how to track and format all of this annotation data. JSON may be one option for storage. "Crowd-reviewing" data may be a preferred approach where multiple linguistics could review select sections of data.

## Choices Management
There are existing tools from AGG that deal with managing choices files. I spent about 7-8 hours trying to sort through them for use in the original inference procedure that outputs and evaluates choices files. Eventually I settled on building my own tools because the AGG tools are very opaque and do not read like an API or python package. Moving forward I feel like an integration is important. There should be some script that (1) take a data structure and convert it to a choices file, (2) read a choices file into a data structure, and (3) evaluate choices files against each other. Maybe these exist and I missed them but I searched diligently and played with code to no avail.

## Machine Learning
Several months (between late 2016 and midway through 2017) will be spent exploring and considering new algorithmic approaches to the map gloss and inference problems. The two are inherently tied together. Thus far deep learning cluster based approaches are the most appealing because they can smooth away outlier mistakes while considering each individual component. The structure of how map gloss runs models will certainly change.

## Next Steps
Gold standard annotation for using ODIN data at the type level

I/O reconsideration (entire pipeline)

Choices reading/exporting (file to DS, DS to file)

Test suite

Conversion to instance level annotation

## Future
Reconsider feature extraction and management

Using existing libraries for updated methodology