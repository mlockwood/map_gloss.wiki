## Dataset

The dataset file contains all of the datasets that from which the model can pull. Use one dataset file for all combinations of models. The dataset file should not have an extension and is a plain text file. To format a dataset file use `@` and then the name desired for the dataset. This name will appear in all outputs and reports.

All subsequent lines until the next dataset definition with `@` will be treated as language lines. A language line must have the ISO 639-3 code for the language followed be a comma (`,`) then the file path of the data for the language. Convention with map_gloss is to use Xigt (see Xigt's [[GitHub|https://github.com/xigt/xigt]]) enriched files for data.

### Dataset Parsing Notation

Refer to [[File Path Parsing Notation|File Path Parsing Notation]] for details on how to shorthand writing paths into the dataset file.

### Dataset Example
`@DEV1`

`ang,{{dev1}}/ang/testsuite-enriched.xml`

`hau,{{dev1}}/hau/testsuite-enriched.xml`

`isl,{{dev1}}/isl/testsuite-enriched.xml`


`@DEV2`

`bre,{{dev2}}/bre/testsuite-enriched.xml`

`cym,{{dev2}}/cym/testsuite-enriched.xml`

`fra,{{dev2}}/fra/testsuite-enriched.xml`

In this example the dataset would produce 2 datasets and 6 languages: (DEV1, ang), (DEV1, hau), (DEV1, isl), (DEV2, bre), (DEV2, cym), and (DEV, fra).

## Model

The model file contains the instructions for building sets of models. Each model has its own training and testing datasets as well as classifiers which execute the gloss mapping.

### Model Parsing Notations

Refer to [[Model Parsing Notations|Model Parsing Notations]] for details on how to construct lines in the model file.

### Model Example

(1) `0x1,dev1&dev2,test,tbl@1.0`

In example (1) the model has an ID of 0x1, will load all languages in datasets dev1 and dev2 for training, will load all languages in test for testing, and it will use the TBL classifier only.

(2) `0x2,dev1&dev2&test,<cross>,tbl@1.0`

In example (2) the model has an ID of 0x1, will load all languages in datasets dev1, dev2, and test for leave-one-out-cross-validation, and it will use the TBL classifier only.

(3) `0x3,dev1!rus&dev2&test,dev1-rus,tbl@1.0`

In example (3) the model has an ID of 0x1, will load all languages in datasets dev1, dev2, and test except dev1's rus (Russian) for training, will load dev1's rus (Russian) for testing, and it will use the TBL classifier only.

Note that these examples use the main classifier (Transformation Based Learning - TBL) that has proven effective for gloss mapping. Other classifiers are available though.

## Choices

The dataset file contains all of the choices files from which the inference model can build a baseline for evaluation. Use one choices file for all inference procedures. The choices file should not have an extension and is a plain text file. To format a choices file use `@` and then the name desired for each dataset. This name will appear in all outputs and reports and should match the name provided to the dataset file.

All subsequent lines until the next dataset definition with `@` will be treated as language lines. A language line must have the ISO 639-3 code for the language followed be a comma (`,`) then the file path of the data for the language.

Choices files follow the conventions of the LinGO Grammar Matrix Customization System (the matrix can be accessed [[here|http://www.delph-in.net/matrix/customize/matrix.cgi]]). The Grammar Matrix is a component of the AGGREGATION project (visit AGGREGATION's [[website|http://depts.washington.edu/uwcl/aggregation/]]).

### Choices Parsing Notation

Refer to [[File Path Parsing Notation|File Path Parsing Notation]] for details on how to shorthand writing paths into the choices file.

### Choices Example

`@DEV1`

`ang,{{dev1}}/ang/choices.up`

`hau,{{dev1}}/hau/choices.up`

`isl,{{dev1}}/isl/choices.up`


`@DEV2`

`bre,{{dev2}}/bre/choices.up`

`cym,{{dev2}}/cym/choices.up`

`fra,{{dev2}}/fra/choices.up`

The above example is very similar to the example in the dataset section and would link to the choices files for each of the language's listed here.