## Definitions

A "node" is an instance of the datase software.  A “network” is composed of one or more nodes.

A "shard" is a node that serves as the authoritative reference for one or more resources.

A “gateway” is a node that accepts client connections.  A node can be both a gateway and a shard, or neither.

A "change" is a single modification to a single resource.  Each resource type must be defined in such a way so that a change is guaranteed to succeed (given that the transaction source knows the resource's initial configuration parameters).  
> For example, an `Integer` resource might support a "set to value" operation and a "add/subtract value" operation.  The resource must be able to accept either operation and change to a well defined state as a result of the operation.  That being said, a "positive integer resource" could define subtraction so-as to change to the well defined state of zero if a subtraction would otherwise leave it below zero.

A "transaction" is an ordered list of changes that act as an indivisible unit: that is, a client will never view part of a transaction as having been applied.

Transactions have a well defined ordering with respect to any individual resource, but not necessarily a global ordering.  The ordering of transactions as applied to a particular resource is determined by the controlling shard for that resource.  The shard assigns each transaction a sequence numbers for each resource it touches.  If a transaction changes resources controlled by more than one shard, it will need to be received and sequenced by multiple shards.

## Isolation Levels

Clients connects to a node in one of the following modes: "prospective", "confirmed", or "locking".  These roughly correspond to the notion of "isolation level" on traditional databases.

In prospective mode, the client sees each resource with all known transactions applied, even if some of those transactions haven't been sequenced with respect to that resource.  Reads never block in prospective mode.  Clients in prospective mode see the changes of their own uncommitted transactions, but not uncommitted from other clients.

In confirmed mode, reads on a resource with un-sequenced transactions block until the transactions are sequenced with respect to that resource.  Reads to on a resource where a sequence number for a transaction has been assigned will return, even if that same transaction is un-sequenced with respect to a different resource.

Any resource can be locked.  To obtain a lock, the gateway requests a lock from the controlling shard, specifying a maximum time to wait if the resource is already locked.  After the lock is obtained, the gateway ensures that it has all of the sequenced transactions for the resource.  The lock is only good as long as the gateway remains connected (as evidenced by heartbeats).  A shard may not sequence any transaction on a resource for which a lock has been obtained, except for a transaction from the locker.  The shard may still forward un-sequenced transactions to other nodes.  

Transactions received by a shard after a resource has been locked will always be applied (sequenced) after that lock is released, before any new locks are granted.

A resource can be marked as "locking-required", which prevents clients from writing to the resource outside of a locking transaction.  A resource can't be created with both the immutable flag and the locking-required flag.

The locking capability introduces the risk of deadlock.  This is possible in read-confirmed mode when only a single transaction is in progress: 
> N locks A, then later B, only to discover that B has sequenced transactions that haven’t been sequenced on A.  N cannot allow reads from A without those new transactions applied, but A cannot sequence new transactions. 

Because of the possibility of deadlocks, a locking transaction may be aborted or killed. I such a case the gateway node notifies the client to allow the client to restart the transaction if desired. 
