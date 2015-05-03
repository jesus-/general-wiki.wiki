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
 * ```db.name_collection.find()```-> Return all the elements of the collections, if it doesn't exist return empty. By default returns around 20 elements (if there is more), you will have to write ```it``` to get more, so mongo creates a cursor with a connection with the server. The connection will be close in ~10 min.
 * ```db.name_collection.find().pretty()``` -> pretify
 * ```db.name_collection.insert({ valid json document})``` --> If collection doesn't exist, create it.
 * ```help ```

#CRUD

Normal | Mongo
------ | -----
create | insert
read   | find
update | update
delete | remove

* ```db.users.findOne({username:'dwight'}, {email: true, _id: false})``` By default the _id is included, so if you want if you don't want to get it, need to explicitly make it false.
* ```db.scores.find({ score : { $gte : 50 , $lte : 60 } } );``` as well there is the query operators as ```$gt and $lt ```, not including. We can use it as well with strings. (using UTF-8).
* ```db.users.find({name: {$regex: "q"},email:{$exists: true, $type:2},})```. mongo supports regex, in this case we will look for all the names that contains q, other examples would be ```$regex:"^A"``` start with A, ```A$``` finish with A etc. If you only want to select documents where a field exists, you can use ```$exists```. And you can query by type as well using ```$type```, the type accept a number defined in the [bson specification](http://bsonspec.org/spec.html), in this case 2 is string.
* ```db.scores.find({$or: [{score: {$lt: 50}},{score: {$gt: 90}}]})``` The $or query parameter accepts an array of querys.
* as $or we can use $and, accepts an array. Usually you won't need it. (and is by default).
* ```db.scores.find( { score : { $gt : 50 }, score : { $lt : 60 } } );``` this WON'T return the scores between 50 and 60, WILL return the scores minor than 60. The reason why is, javascript generates and object with ```{score : {$gt : 50}}``` and then, in the same object add ```{score : { $lt : 60 } }}```, so the last one will override the first one.
* If you execute this query ```db.products.find( { tags : "shiny" } );```, you can return two kind of documents:
 * ```{ _id : 42 , name : "Whizzy Wiz-o-matic", tags : [ "awesome", "shiny" , "green" ] }``` -> look inside arrays as well!!
 * ```{ _id : 1040 , name : "Snappy Snap-o-lux", tags : "shiny" }```