## Resources (A.K.A. Objects)

A traditional relational database management system allows for a particular ontology of object types (tables, rows, sequences, indexes etc).  Similarly, Ink allows for several different object (also called resource) types.  Some of the types supported by Ink correspond to those found in a filesystem (directories, files, symlinks), others correspond to programming language constructs (e.g. List, Set), and finally others map to cloud computing resources (e.g. serverless function, load balancer, message queue).

## Resource Types
The type of an resource cannot be changed once the resource is created.  This is necessary so that nodes know which operations will be valid for that object.  Any object may be marked as `immutable`, which prevents them from being changed outside of the transaction that creates them.  The following object types are available:
