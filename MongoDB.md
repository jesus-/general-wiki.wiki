#Certification Developers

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

##Mongo Shell
* Allows JS commands. But instead of ```console.log``` use ```print```
* For start a mongodb sever, with the values by default use ```mongod```.
* Enter in the interactive shell with ```mongo```.
* Commands:
 * ```show dbs```
 * ```use name_db``` -> Use that DB, if it doesn't exist it creates one.
 * ```show collections```
 * We can use the CRUD commands (find, insert, update, count...).

##CRUD

Normal | Mongo
------ | -----
create | insert
read   | find
update | update
delete | remove

###Basic operations

* ```db.name_collection.find()```-> Return all the elements of the collections, if it doesn't exist return empty. By default returns around 20 elements (if there is more), you will have to write ```it``` to get more, so mongo creates a cursor with a connection with the server. The connection will be close in ~10 min.
* ```db.name_collection.find().pretty()``` -> pretify
* ```db.name_collection.insert({ valid json document})``` --> If collection doesn't exist, create it.
* ```help ```
* ```db.name_collection.count({...options})``` -> Count elements.
* ```db.name_collection.update({option_to_find}, { object to replace})``` --> look for the object/s defined in the first operand, and replace it by the object of the second (all but the _id), ** the second object replace!!, if the object to replace has more fields, they are gone!**, by default only update 1, if you want them to update multiple you have to include the option {multi:true}, if we want to insert if the document doesn't exist we can add {upsert:true} (it it will add an element with _id, the $set, and even the condition objects, if the condition is for example {hola:{$gt: 50}}, it won't add it cause it doesn't now the specific value.
* If we want to use the update to actually update a field (instead of replace), we can use:
 * ```db.collection.update({options_find},{$set:{field:value}})``` (to set a field, if it doesn't exist is created) 
 * ```db.collection.update({options_find},{$inc:{field:value to inc}})``` (to increment a field by a quantity, if not exist create with that quantity)
 * ```db.collection.update({options_find},{$unset:{field:1}})``` delete the field (no matter what is the value 1, 0, '', always delete it).
* If we want to make operations on arrays we can use:
 * ```db.friends.update( { _id : "Mike" }, { $push : { interests : "skydiving" } } );``` --> add a element.
 * ```db.friends.update( { _id : "Mike" }, { $pop : { interests : 1 } } );``` --> pop an element, if is 1 pop, if is -1 shift.
 * ```db.friends.update( { _id : "Mike" }, { $addToSet : { interests : "skydiving" } } );``` --> add one element to the array **if it doesnt exist**.
 *``` db.friends.update( { _id : "Mike" }, { $pushAll: { interests : [ "skydiving" , "skiing" ] } } );``` --> add the elements (no matter if exist or not).
 * ```db.friends.update( { _id : "Mike" }, { $pull : { interests : "skydiving" } } );``` --> pull the element "skydivint" from the array (delete it if exist).
 * ```db.friends.update( { _id : "Mike" }, { $pull : { interests : ["skydiving","another"] } } );``` --> pull the elements from the array if exists.
* For delete we have two options:
 * If we want to delete objects by conditions or all of them one by one: ```db.collection.remove({})```, if we don't specify anything inside the object {}, then deletes all one by one.
 * If we want to delete all:  ```db.collection.drop()``` doesn't take arguments, removes the collection and the index associate with that DB, is much faster.
###Query operators

* ```db.users.findOne({username:'dwight'}, {email: true, _id: false})``` By default the _id is included, so if you don't want to get it returned, need to explicitly make it false.
* ```db.scores.find({ score : { $gte : 50 , $lte : 60 } } );``` as well there is the query operators as ```$gt and $lt ```, not including. We can use it as well with strings. (using UTF-8).
* ```db.users.find({name: {$regex: "q"},email:{$exists: true, $type:2},})```. mongo supports regex, in this case we will look for all the names that contains q, other examples would be ```$regex:"^A"``` start with A, ```A$``` finish with A etc. If you only want to select documents where a field exists, you can use ```$exists```. And you can query by type as well using ```$type```, the type accept a number defined in the [bson specification](http://bsonspec.org/spec.html), in this case 2 is string.
* ```db.scores.find({$or: [{score: {$lt: 50}},{score: {$gt: 90}}]})``` The $or query parameter accepts an array of queries.
* as $or we can use $and, accepts an array. Usually you won't need it. (and is by default).
* ```db.scores.find( { score : { $gt : 50 }, score : { $lt : 60 } } );``` this WON'T return the scores between 50 and 60, WILL return the scores minor than 60. The reason why is, javascript generates and object with ```{score : {$gt : 50}}``` and then, in the same object add ```{score : { $lt : 60 } }}```, so the last one will override the first one.
* If you execute this query ```db.products.find( { tags : "shiny" } );```, you can return two kind of documents:
 * ```{ _id : 42 , name : "Whizzy Wiz-o-matic", tags : [ "awesome", "shiny" , "green" ] }``` -> look inside arrays as well!!
 * ```{ _id : 1040 , name : "Snappy Snap-o-lux", tags : "shiny" }```
* This query ```db.users.find( { friends : { $all : [ "Joe" , "Bob" ] }, favorites : { $in : [ "running" , "pickles" ] } } )``` look for the documents where friends countains both "joe" and "Bob", and favorites contains either "running" or "pickles". For example ```{ name : "Cliff" , friends : [ "Pete" , "Joe" , "Tom" , "Bob" ] , favorites : [ "pickles", "cycling" ] }```
*  When you query by ":", if there is not a query operator in the right ("$"), will compare byte by byte the value, so for example if you try to query like ```db.users.find({email: {work:"work_email", home: "home email:}})```, only will work if the document you are querying has the same order. For example if we have the document: ```{ "_id" : ObjectId("5545b07c1a5894316501f3ec"), "a" : { "a" : "a", "b" : "b", "c" : "c" } }``` no one of this queries will return it:
 * ```db.hola.find({a:{b:"b",c:"c"}})```
 * ```db.hola.find({a:{b:"b",c:"c"}})```
 * ```db.hola.find({a:{c:"c"}})```
we will need to do them with dot notation:
 * ```db.hola.find({"a.c":"c","a.b":"b"})```

###Cursors

In the shell you can get a cursor running ```cur = db.collection_name.find();null;```, with the null at the end you are making then not to send the documents of the query. So you can start dealing with the cursor for the beginning.
Before retrieve the Cursor we can specify different options, (with the null, we don't execute it), they will be execute int he server.
* ```cur.limit(2); null;``` This means that the cursor will have a limit of 2 (when it returns 2 elements is finished).
* ```cur.sort({name: -1}); null;```. Sort the cursor in a specific way.
* ```cur.skip(3);null;```. Skip the first values. 

What you can do with the cursor:
* ```cur.hasNext()```
* ```cur.next()``` actually execute the cursor.


