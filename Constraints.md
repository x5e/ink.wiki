Constraints probably won't be implemented in the initial version of the software.

Constraints come in two types: change constraints and level constraints.  In both cases the constraints must be attached at resource creation time.  Constraints may not be added or removed from an existing resource.

Change constraints limit what a single transaction can do, irrespective of the state of the resource.  Examples of change constraints could be:
* Don't allow a single transaction to debit an account more than $100.
* Don't allow a single transaction to grow a log file more than 4 kb.

Any node a client connects to can check that a proposed transaction fulfills change constraint conditions.  If it doesn't the node must reject the transaction.

A resource may be created with a level constraint only if it's also created with the locking-required flag.  The gateway node (not the shard) must ensure that the transaction doesn't violate the level constraint before finalizing it.  Examples of level constraints might be:
* Don't allow a bank balance to be negative.
* Don't allow a log file to grow to more than 1 GB in total size.
