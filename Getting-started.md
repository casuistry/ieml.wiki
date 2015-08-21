# Data

Data is saved under ieml.json using the following basic schema:


    { 
      "_id" : ObjectId("55d20d7a72066f4bfa3680ca"), 
      "IEML" : "t.a.-k.a.-'", 
      "FR" : "fonction publique", 
      "EN" : "public service", 
      "PARADIGM" : "0", 
      "LAYER" : "3", 
      "CLASS" : "4" 
    }

with this index as shown from the mongo shell command db.terms.getIndexes()

    [
        {
                "v" : 1,
                "key" : {
                        "_id" : 1
                },
                "name" : "_id_",
                "ns" : "db3.terms"
        },
        {
                "v" : 1,
                "unique" : true,
                "key" : {
                        "IEML" : 1,
                        "FR" : 1,
                        "EN" : 1
                },
                "name" : "IEML_1_FR_1_EN_1",
                "ns" : "db3.terms",
                "sparse" : true
        }
    ]

Value of "IEML", "FR" and "EN" is unique in the collection.

# Database

* Using MongoDB 3.0.3 on Windows 64 2008 R2+
* Create a directory for the database data (example: C:\data\db)
* Execute mongod to start the database
* Execute mongo --shell to interact with the database ([mongo](http://docs.mongodb.org/manual/reference/mongo-shell/))

### Create a database
From mongo shell:

`> use db3`

Results in:

`switched to db db3`

Check it:

`> show dbs`

Results in:

`local  0.078GB`
`test   0.078GB`

Our database index_tests does not show up yet, you need to put something in it first! Otherwise it will show up as: `db3  0.078GB`

### Populate database

Create a collection:

`db.createCollection("terms", { capped: false, autoIndexId: true } )`							  

Results in:

`{ "ok" : 1 }`

Create an index:

`> use db3
db.terms.createIndex( { "IEML" : 1, "FR" : 1, "EN" : 1 }, { unique: true, sparse:true } )`


Results in:

`{`
        `"createdCollectionAutomatically" : true,`
        `"numIndexesBefore" : 1,`
        `"numIndexesAfter" : 2,`
        `"ok" : 1`
`}`

Add a document:

`> db.terms.insert({ ... })`

Results in:

`WriteResult({ "nInserted" : 1 })`

Verify it:

`> db.terms.find()`

Results in:

`{ ... }`

Check the database again:

`> show dbs`

Results in:

`db3          0.078GB`
`local        0.078GB`
`test         0.078GB`

Check if we can add the same document:

`> db.terms.insert( { ... } )`

Results in:

    WriteResult({
        "nInserted" : 0,
        "writeError" : {
                "code" : 11000,
                "errmsg" : "**E11000 duplicate key error index: db3.terms**.$
                            ieml_1_terms.lang_1 dup key: { : \"S:B:T:.\", : \"EN\" }"
        }
    })

So we cannot add blatantly obvious duplicates. One of the to-do tasks is to test if the data will indeed be unique...

### Import data to database

1. Create your database 
2. Add an index to your database
3. Use the ieml.json file in the following command:

`C:\Program Files\MongoDB\Server\3.0\bin>mongoimport --db db3 --collection terms --file C:\Users\casuistry\Desktop\IEML\Architecture\ieml.json` 

Where "db3" is your database name, and "terms" is your collection name. These can be whatever you choose, and not necessarily the names in this example. This results in:

`> db.terms.stats()`

     {
        "ns" : "db3.terms",
        "count" : 2312,
        "size" : 547968,
        "avgObjSize" : 237,
        "numExtents" : 4,
        "storageSize" : 696320,
        "lastExtentSize" : 524288,
        "paddingFactor" : 1,
        "paddingFactorNote" : "paddingFactor is unused and unmaintained in 3.0.
         It remains hard coded to 1.0 for compatibility only.",
        "userFlags" : 1,
        "capped" : false,
        "nindexes" : 2,
        "totalIndexSize" : 359744,
        "indexSizes" : {
                "_id_" : 89936,
                "IEML_1_FR_1_EN_1" : 269808
        },
        "ok" : 1
     }

# Node.js and Express.js

Install Node.js v0.12.4 (or other versions). Then follow instructions [here](http://cwbuecheler.com/web/tutorials/2014/restful-web-app-node-express-mongodb/). There is one deviation from the example, and it is that instead of "Monk", "mongoskin" is used. This is the driver for the database. Some examples for mongoskin are [here](http://www.hacksparrow.com/mongoskin-tutorial-with-examples.html).

You need to do the following:

`npm install mongoskin`

The web application was created under:

`C:\webapp\myapp\app `

Express creates the whole framework for you which includes all the files you need to show a "hello world" application. To read from the database and display on the browser, the following files need to be created or modified (from root C:\webapp\myapp\app):

1. views\layout.jade               [not used as of Aug 21]
2. views\index.jade                [not used as of Aug 21]
3. public\stylesheets\style.css    [not used as of Aug 21]
4. public\javascripts\global.js    [not used as of Aug 21]
5. app.js
6. routes\ieml.js
7. \views directory                [as of Aug 21]
8. \public directory               [as of Aug 21]

### Run it!

If all works as advertised, you should be able to see something on:

`http://localhost:8080/material`
