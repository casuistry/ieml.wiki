# Data

Data is saved under ieml.db.csv and ieml.json using the following schema:

`{
        "ieml" : "S:B:T:.",
        "terms" : [
                {
                        "lang" : "FR",
                        "means" : "something"
                },
                {
                        "lang" : "EN",
                        "means" : "somethingElse"
                }
        ]
}`

Value of "ieml" will be unique in the collection, and values of terms.lang will be unique in the terms array.

# Database

* Using MongoDB 3.0.3 on Windows 64 2008 R2+
* Create a directory for the database data (example: C:\data\db)
* Execute mongod to start the database
* Execute mongo --shell to interact with the database ([mongo](http://docs.mongodb.org/manual/reference/mongo-shell/))

### Create a database
From mongo shell:

`> use index_tests`

Results in:

`switched to db index_tests`

Check it:

`> show dbs`

Results in:

`local  0.078GB`
`test   0.078GB`

Our database index_tests does not show up yet, you need to put something in it first! 

### Populate database

Create a collection:

`db.createCollection("collection1", { capped: false, autoIndexId: true } )`							  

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

`> db.ieml.insert( { ieml: "S:B:T:.", terms: [{lang:"FR",means:"something"},{lang`
`:"EN",means:"somethingElse"}]  } )`

Results in:

`WriteResult({ "nInserted" : 1 })`

Verify it:

`> db.ieml.find()`

Results in:

`{ "_id" : ObjectId("5586d428199577a223cb319f"), "ieml" : "S:B:T:.", "terms" : [`
`{ "lang" : "FR", "means" : "something" }, { "lang" : "EN", "means" : "somethingE`
`lse" } ] }`

Check the database again:

`> show dbs`

Results in:

`index_tests  0.078GB`
`local        0.078GB`
`test         0.078GB`

Check if we can add the same document:

`> db.ieml.insert( { ieml: "S:B:T:.", terms: [{lang:"FR",means:"something"},{lang`
`:"EN",means:"somethingElse"}]  } )`

Results in:

`WriteResult({`
        `"nInserted" : 0,`
        `"writeError" : {`
                `"code" : 11000,`
                `"errmsg" : "**E11000 duplicate key error index: index_tests.ieml**.$`
`ieml_1_terms.lang_1 dup key: { : \"S:B:T:.\", : \"EN\" }"`
        `}`
`})`

So we cannot add blatantly obvious duplicates. One of the to-do tasks is to test if the data will indeed be unique...

### Import data to database

1. Create your database 
2. Add an index to your database
3. Use the ieml.json file in the following command:

`C:\Program Files\MongoDB\Server\3.0\bin>mongoimport --db test --collection collection1 --file C:\Users\casuistry\Desktop\IEML\Architecture\ieml.json` 

Where "test" is your database name, and "collection1" is your collection name. These can be whatever you choose, and not necessarily the names in this example. This results in:

`> db.collection1.stats()`
`{`
        `"ns" : "test.collection1",`
        `"count" : 2312,`
        `"size" : 568208,`
        `"avgObjSize" : 245,`
        `"numExtents" : 4,`
        `"storageSize" : 696320,`
        `"lastExtentSize" : 524288,`
        `"paddingFactor" : 1,`
        `"paddingFactorNote" : "paddingFactor is unused and unmaintained in 3.0.`
`It remains hard coded to 1.0 for compatibility only.",`
        `"userFlags" : 1,`
        `"capped" : false,`
        `"nindexes" : 2,`
        `"totalIndexSize" : 335216,`
        `"indexSizes" : {`
                `"_id_" : 89936,`
                `"ieml_1_terms.lang_1" : 245280`
        `},`
        `"ok" : 1`
`}`

# Node.js and Express.js

Install Node.js v0.12.4 (or other versions). Then follow instructions [here](http://cwbuecheler.com/web/tutorials/2014/restful-web-app-node-express-mongodb/). There is one deviation from the example, and it is that instead of "Monk", "mongoskin" is used. This is the driver for the database. Some examples for mongoskin are [here](http://www.hacksparrow.com/mongoskin-tutorial-with-examples.html).

You need to do the following:

`npm install mongoskin`

The web application was created under:

`C:\webapp\myapp\app `

Express creates the whole framework for you which includes all the files you need to show a "hello world" application. To read from the database and display on the browser, the following files need to be created or modified (from root C:\webapp\myapp\app):

1. views\layout.jade
2. views\index.jade
3. public\stylesheets\style.css
4. public\javascripts\global.js
5. app.js
6. routes\ieml.js

### Run it!

If all works as advertised, you should be able to see something on:

`http://localhost:3000/`

# Notes

This uses JQuery and loads everything as soon as the DOM is created (on first page load). Probably not what we want to do.

Although there are links on the displayed page, they do not work yet.