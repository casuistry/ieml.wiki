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

Using MongoDB 3.0.3 on Windows 64 2008 R2+
Create a directory for the database data (example: C:\data\db)
Execute mongod to start the database
Execute mongo --shell to interact with the database ([mongo](http://docs.mongodb.org/manual/reference/mongo-shell/))

## Create a database
From mongo shell:

`> use index_tests`

Results in:

`switched to db index_tests`

Check it:

`> show dbs`

Results in:

`local  0.078GB`
`test   0.078GB`

Our database index_tests does not show up yet, you need to put something in it first! Create an index:

`> db.ieml.createIndex( { "ieml" : 1, "terms.lang" : 1 }, { unique: true, sparse:`
 `true } )`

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