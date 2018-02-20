
## Directory
A mapping of UTF-8 strings to ObjectsIds.  Each key is limited to 255 bytes, and the object id must correspond to an object that actually exists.  Users should not rely on a specific ordering of the key, value pairs.  They keys must not contain the `/` character or `\x00`.  The specific values `.` and `..` are reserved.  

A SimpleDirectory resource supports the following operations via the REST API:
* `GET` returns the String to ObjectId mapping as a JSON.
* `PATCH` JSON Object mapping strings to ObjectIds or `null`.  
A `null` value implies deleting the entry.
* `DELETE` on sub-object is equivalent to `PATCH`ing the directory with an entry of `null`.
* `PUT` operation on a sub entry will first create the sub entity and then add/replace it in the directory, in one transaction.  Note that a `PUT` operation applied to a directory itself replaces the directory with a new Object (and ObjectId) rather than changing it.

## File

## Bolder
A file of arbitrary length.  The REST API supports the following operations on existing files:
* `GET`
* `PATCH` (byte range specified in header)
* `POST` to change file size (trim or expand)
