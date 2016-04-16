Object storage
--------------
**What?** Implement a method to easily save/load PyEMMA high-level objects to/from disk.

**Why?** To facilitate interactive or scripted analysis in with large datasets. Pickling is not well-defined because it's a priori not defined which attributes are data belonging to an object, and which are just links to other resources.

Estimators
----------
