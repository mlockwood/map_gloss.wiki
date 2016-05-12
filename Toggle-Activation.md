## Overview

For development purposes it is important for evaluation statistics to be produced in order to help improve the modelling. This would be problematic in production for those using the system to produce automated outputs for some other task. A toggle allows the activation or deactivation of all evaluation for map_gloss.

## Toggle

In `map_gloss/src/gloss/constants.py` there is a variable called EVAL. When set to True it will cause all evaluation processes to run. When set to False, which is currently the default, it will not evaluate any processes.