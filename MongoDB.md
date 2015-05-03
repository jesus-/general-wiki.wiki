##Certification Developers

MongoDB is schemaless (different documents supports different schemas) and document oriented. But it doesn't supports Joins.

Sacrifice some functionality to get more horizontal scalability, Mongodb:
* No Join. -> Joins are not good for horizontal scalability.
* No support transactions -> Not good about horizontal scalability.
* Documents can be > 16 MB.

About the transactions, ACID (Atomicity, Consistency, Isolation, Durability)[??](http://en.wikipedia.org/wiki/ACID) is a set of properties that guarantee that database transactions are processed reliably.  Mongo only supports transactions at the document level; does not support multi-document transactions.

**mongorestore**

Write data from files to DB created by ```mongodump```:
```mongorestore dump``` --> Write from a mongodump (in the directory you are, should be a dump folder, inside there will be different folders (the collections), and inside each folder a bson and json with info of the indexes.
```mongorestore --collection people --db accounts dump/accounts/people.bson``` restore one collection, specifying all the information. 

#Mongo Shell
* Allows JS commands. But instead of ```console.log``` use ```print```
* For start a mongodb sever, with the values by default use ```mongod```.
* Enter in the interactive shell with ```mongo```.
* Commands:
 * ```show dbs```
 * ```use name_db``` -> Use that DB, if it doesn't exist it creates one.
 * ```show collections```
 * ```db.name_collection.find()```-> Return all the elements of the collections, if it doesn't exist return empty.
 * ```db.name_collection.insert({ valid json document})``` --> If collection doesn't exist, create it.
 * ```help ```

#CRUD

Normal | Mongo
------ | -----
create | insert
read   | find
update | update
delete | remove
