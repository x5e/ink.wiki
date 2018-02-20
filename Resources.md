## Resources (A.K.A. Objects)

A traditional relational database management system allows for a particular ontology of object types (tables, rows, sequences, indexes etc).  Similarly, Ink allows for several different object (also called resource) types.  Some of the types supported by Ink correspond to those found in a filesystem (directories, files, symlinks), others correspond to programming language constructs (e.g. List, Set), and finally others map to cloud computing resources (e.g. serverless function, load balancer, message queue).

## Resource Types
The type of an resource cannot be changed once the resource is created.  This is necessary so that nodes know which operations will be valid for that object.  Any object may be marked as `immutable`, which prevents them from being changed outside of the transaction that creates them.  The following object types are available:

## Account Object
Points to a Simple Directory (the account root), also has a Public Key.  Note that the Account Object is typically owned by the root user, allowing them to change the public key for an account.

## Simple Directory
A mapping of UTF-8 strings to ObjectsIds.  Each key is limited to 255 bytes, and the object id must correspond to an object that actually exists.  Users should not rely on a specific ordering of the key, value pairs.  They keys must not contain the `/` character or `\x00`.  The specific values `.` and `..` are reserved.  

A SimpleDirectory resource supports the following operations via the REST API:
* `GET` returns the String to ObjectId mapping as a JSON.
* `PATCH` JSON Object mapping strings to ObjectIds or `null`.  
A `null` value implies deleting the entry.
* `DELETE` on sub-object is equivalent to `PATCH`ing the directory with an entry of `null`.
* `PUT` operation on a sub entry will first create the sub entity and then add/replace it in the directory, in one transaction.  Note that a `PUT` operation applied to a directory itself replaces the directory with a new Object (and ObjectId) rather than changing it.

## Pebble
Object type that's a byte string up to 4k in length.  Supports the following operations:
* `GET` Returns the associated data.
* `POST` Replace the string entirely.
Note that there is no partial replacement of data: the whole string must be rewritten if it's to be changed.

## Bolder
A file of arbitrary length.  The REST API supports the following operations on existing files:
* `GET`
* `PATCH` (byte range specified in header)
* `POST` to change file size (trim or expand)

## Document
A mapping of String keys to JSON values.  REST API supports the following operations:
* `PUT` (The original creation on). Upload a new JSON document and create a new ObjectId.
* `PATCH` Change the value of a subset of the Key Value Pairs.

## Set
A set of other resources.  Supports adding a resource by ID or removing it by ID.  Both operations are idempotent.

## List
An ordered list of references to other resources.  Supports `push` (at end), pop (at end), shift (remove from beginning), `unshift` (add object id to beginning), `insert` (before first occurrence of specific object id, or at end if not present), `remove` all occurrence of Object Id, and `clear` (remove all items).  Also supports promote (object ID) and demote (object ID), which move the first occurrence of an object up (closer to beginning) or down (closer to end).  In the case of promote and demote, the operations have no effect if the item is not present or is at the end. 