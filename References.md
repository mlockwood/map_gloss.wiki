## Overview

References began as a mapping for comparing unmapped glosses to final mapped glosses. They serve many purposes and are used as a standard for this project. The script `map_gloss/src/gloss/references.py` contains a `Language` class which stores the references in addition to a set of final grams for the language. For a full explanation of references consider reading the thesis paper for this project: <https://digital.lib.washington.edu/researchworks/handle/1773/35604>.

## Load References

After the model(s) have run using `process_models()` there will be a set of `.ref` files located in the directory specified by the `out_path`. Calling `load_references()` with the only parameter of `out_path` set to the same `out_path` used for `process_models()` will successfully load the references and the final grams for every unique model, dataset, and language pair. These are stored in the `Language` class.

## Accessing References

The `Language` class stores objects with five attributes:

`model`: The model ID for the model used to classify the final gram set for the language

`dataset`: The dataset for the language

`iso`: The ISO 639-3 code for the language

`reference`: A python dictionary where keys are input glosses and values are the model's classification of that input gloss's final gram

`final`: A python dictionary where keys are the final grams for the language and all values are set to True; this effectively creates a set for the language

map_gloss does not link to any databases. Therefore to be able to retrieve these objects a dictionary was created for the `Language` class called `objects`. `Language.objects` has keys of tuples with the representation (model, dataset, iso) and values equal to the object which corresponds to the unique model, dataset, and language. To retrieve a particular language the following code is of use:

    if ('0x1', 'dev1', 'ang') in Language.objects:
        language = Language.objects[('0x1', 'dev1', 'ang')]

Another approach would be to iterate through the `Language.objects` dictionary and apply some behavior to every object. With the object, it is then easy to call `language.references` to retrieve the references dictionary or `language.final` to retrieve the final set of grams classified by the model.