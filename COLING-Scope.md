## Project Managment

### Initial Scope
This document has been prepared to scope the work required to successfully submit a paper for COLING.

### Establishing Due Dates
Following this document, a project management tool will be used to set due dates for each task.

### Reports
Weekly reports will be made to document current progress in a very succinct form.

## Data

### Collect more Data
The current data from Language CoLLAGE is too limited and focused. It contains single or dual author sources that are for the most part internally consistent. There are not many Interlinear Gloss Text (IGT) examples in each language. This decreases the model performance and in some cases is so poor that assuming the final results represent the model's true behavior is unfair. Gathering more data from mixed sources will increase the breadth of resources from which the model can improve classification performance as well as test how robust the model is against languages with mixed inputs from multiple authors.

NEEDS: Recommendations from Fei about how to download and manage ODIN data, recommendations about what other data to extract and to what level it should be cleaned.

### Build a Cluster
The map gloss and inference procedure with evaluation takes about forty-five (45) seconds to run on a local machine that has a strong processor and a large supply of RAM. The amount of data expected for the needs of this project will significantly expand runtime to accommodate loading of the data, training the model, testing the model, evaluating the model, and outputting files. A distributed cluster would reduce runtime and better manage the data. Condor may be one option but using a service like Hadoop may be preferable. This preference comes down to resources for me as the develop to fix errors and build a proper system as well as the ability for someone else to utilize the data and produce the same results. It is far more likely that others would have experience with Hadoop than Condor.

## Scripting

### Revise Model Options
Import scikit_learn algorithms and other models for testing different model combinations. Create scripting that will populate the model configuration file automatically with different permutations of interpolated models. Use automated feedback for the model to keep learning which combinations and approaches are the best and ultimately recommend a model that best matches the data. Then evaluate on this model.

### Expand Inference (OPTIONAL)
Utilize inference on other categories outside of tense, aspect, and mood. This will require increased knowledge on how to use the scripts for managing choices files. This may be a time consuming effort and so far the inference results were not very positive. This seems to be related moreso to the Language CoLLAGE data than to the concepts themselves. The TEST set in particular is very noisy and its languages do not contain much IGT. This inhibited the inference scripts from being able to perform well.

NEEDS: Decision-making help on whether this is a good investment of time. If so assistance from EMB students on how to understand and run the choices file scripts.

## Writing

### Initial Draft
An initial draft would focus on structure and new content. Some content will originate from the thesis but the initial draft should focus on the developments since the thesis. The goal of this draft is to make sure the paper is on track.

NEEDS: Direction on how to format a COLING paper, this may be obtained from the COLING website.

### Second Draft
A full revision to the initial draft with precise terminology and final results. The goal of this draft is to ensure the paper is logically consistent and clearly communicated.

### Final Draft
A final draft will be prepared that takes into account any changes recommended. The goal of this draft is to remove errors/typos and ensure it is ready for submission.