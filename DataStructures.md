
## String
Object type that's a byte string up to 4k in length.  Supports the following operations:
* `GET` Returns the associated data.
* `POST` Replace the string entirely.
Note that there is no partial replacement of data: the whole string must be rewritten if it's to be changed.

## JSONB
Corresponds to the Postgres JSONB data type.

## Document
A mapping of String keys to JSON values.  REST API supports the following operations:
* `PUT` (The original creation on). Upload a new JSON document and create a new ObjectId.
* `PATCH` Change the value of a subset of the Key Value Pairs.

## Set
A set of other resources.  Supports adding a resource by ID or removing it by ID.  Both operations are idempotent.

## List
An ordered list of references to other resources.  Supports `push` (at end), pop (at end), shift (remove from beginning), `unshift` (add object id to beginning), `insert` (before first occurrence of specific object id, or at end if not present), `remove` all occurrence of Object Id, and `clear` (remove all items).  Also supports promote (object ID) and demote (object ID), which move the first occurrence of an object up (closer to beginning) or down (closer to end).  In the case of promote and demote, the operations have no effect if the item is not present or is at the end. 