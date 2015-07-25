# Defining database schema

You may define multiple databases in your web application. Each database has a name and a version (see below for details on schema versioning). To use an indexed.db-es6 database, you need to provide a schema for it. The database schema describes the structure of the database and how the data will be organized within it.

## Basic schema

The simplest way to define a database schema for yuor application is using a plain object:

```javascript
import DBFactory from "bower_components/indexed-db.es6/DBFactory"

DBFactory.open("my database", {
  version: 1, // it is good practice to set the initial schema version
              // number to 1
  objectStores: [{
    name: "fooBar",
    keyPath: null, // use a string or an array of strings to use in-line
                   // keys, or null to use out-of-line keys. the keyPath
                   // field is optional and defaults to null
    autoIncrement: true, // optional, defaults to false
    indexes: [{ // optional, defaults to an empty array
      name: "some index",
      keyPath: "categories", // use a string or an array of strings
      unique: false, // optional, defaults to false
      multiEntry: true // optional, defaults to false
    }]
  }]
}).then((database) => {
  // connection successfuly established!

  database.close() // do not forget to close the connection when you are
                   // done
}).catch((error) => {
  // Failed to establish the connection. Check the description of the error
  // for more details.
})
```

In case you prefer a more type-checked approach, you may use the schema-declaration classes:

```javascript
import DBFactory from "bower_components/indexed-db.es6/DBFactory"
import DatabaseSchema from
    "bower_components/indexed-db.es6/schema/DatabaseSchema"
import ObjectStoreSchema from
    "bower_components/indexed-db.es6/schema/ObjectStoreSchema"
import IndexSchema from "bower_components/indexed-db.es6/schema/IndexSchema"

DBFactory.open("my database",
  new DatabaseSchema(1,
    new ObjectStoreSchema("fooBar", null, true,
      new IndexSchema("some index", "categories", false, true)
    )
  )
}).then((database) => {
  // connection successfuly established!

  database.close() // do not forget to close the connection when you are
                   // done
}).catch((error) => {
  // Failed to establish the connection. Check the description of the error
  // for more details.
})
```

The schema classes check the input you provide to their constructors, but unlike the plain objects, they are harder to extend (which may be an issue in case indexed-db.es6 get a support for plug-ins). Feel free to pick any of these two options you are more comfortable with.

## Schema versioning

Since IndexedDB is an HTML5 database stored at the client side and you may issue updates to your web application, the schema is versioned and it is always necessary to provide schema for all past and the current version of your application's database.

As an example, let's take our schema we used above (with the fields using the default values being left out) and see what it may look like after being upgraded twice:

```javascript
import DBFactory from "bower_components/indexed-db.es6/DBFactory"
import PromiseSync from "bower_components/indexed-db.es6/PromiseSync"

DBFactory.open("my database", {
  version: 1,
  objectStores: [{
    name: "fooBar",
    autoIncrement: true,
    indexes: [{
      name: "some index",
      keyPath: "categories",
      multiEntry: true
    }]
  }]
}, {
  version: 2,
  fetchBefore: [{
    objectStore: "fooBar",
    preprocessor: (record, primaryKey) => {
      if (!record.hasOwnProperty("meta")) {
        record.meta = {}
      }
      record.meta.lastUpdate = new Date()
      return record
    }
  }], // optional, defaults to empty array
  objectStores: [{ // object stores can be added, removed, or have their
                   // indexes modified
    name: "fooBar",
    autoIncrement: true,
    indexes: [{ // indexes can be created, removed and modified
      name: "some index",
      keyPath: "categories",
      multiEntry: true
    }, {
      name: "another index",
      keyPath: "meta.lastUpdate"
    }]
  }],
  after: (transaction, records) => { // optional, defaults to a blank
                                     // function
    let fooBar = transaction.getObjectStore("fooBar")
    return PromiseSync.all(records.fooBar.map((recordAndKey) => {
      let {record, key} = recordAndKey
      return fooBar.put(record, key)
    }))
  }
}, {
  version: 3,
  fetchBefore: ["fooBar"], // you can use simple strings containing object
                           // store names if no preprocessing is needed
  objectStores: [{
    name: "fooBarBaz",
    keyPath: "id",
    autoIncrement: true,
    indexes: [{
      name: "some index",
      keyPath: "categories",
      multiEntry: true
    }, {
      name: "another index",
      keyPath: "meta.lastUpdate"
    }]
  }],
  after: (transaction, records) => {
    let fooBarBaz = transaction.getObjectStore("fooBarBaz")
    return PromiseSync.all(records.fooBar.map((recordAndKey) => {
      let {record} = recordAndKey
      return fooBarBaz.add(record) // this will generate new primary keys
                                   // for all records
    }))
  }
}).then((database) => {
  // connection successfuly established!

  database.close() // do not forget to close the connection when you are
                   // done
}).catch((error) => {
  // Failed to establish the connection. Check the description of the error
  // for more details.
})
```

Note: Because the schema in your application will only grow, it is recommended to place the declaration(s) into a separate module.

As you can see, the upgraded database schemas may contain two additional fields: `fetchBefore` and `after`. The `fetchBefore` field specified the object stores from which the records should be fetched before the database schema is upgraded. The `after` callback may perform any operations within the database migration transaction to complete the schema migration to the new version.

The `fetchBefore` record preprocessor callbacks will receive the current record and its primary key as arguments and may return one of the following values:
- the preprocessed record, which will be then passed to the `after` callback
- `UpgradedDatabaseSchema.SKIP_RECORD` from the `schema/UpgradedDatabaseSchema` module if the record should be left as it is and should not be included in the records passed to the `after` callback
- `UpgradedDatabaseSchema.DELETE_RECORD` from the `schema/UpgradedDatabaseSchema` module if the record should be immediately deleted (the record will not be passed to the `after` callback

The `after` callback will receive the read-write `Transaction` instance, which it can use to save the data prepared by the `fetchBefore` and/or do other necessary operations, and a plain object that has its fields matching the names of the object stores from which the data was fetched. The values of the fields are arrays of the fetched records that were not deleted nor skipped.

The `after` callback must return a `PromiseSync` (like all transaction operations do), which is a synchronous alternative to the `Promise/A+` native ES6 promises. This is necessary, because an asynchronous promise could execute its callback chain **after** the transaction is committed automatically by the browser due to no operation pending and break the schema and data migration process. Also, Firefox allows executing operations on a transaction only from the call stack that created the transaction or triggered a transaction operation completion callback.

## Observing database schema migration

Migrating the database schema may take some time if there are multiple schema versions to iterate through and records have to be fetched and updated. To improve the UX while your application is being updated, you may want to observe whether a schema migration is in progress.

Because the promise returned by the `DBFactory.open(...)` method resolves after the schema has been migrated (if the migration was needed), the `DBFactory` provides additional static methods for observing schema migrations on pending connection opening requests: `addMigrationListener(listener: function)` and `removeMigrationListener(listener: function)`.

The `listener` is a callback function that will receive the following arguments every time a database schema migration is started:
- the name of the database being migrated
- the version of the database before migration (set to `0` if the database is being created)
- the version of the database after migration (matches the largest version number in the provided database schemas)
- a promise that resolves when the migration is completed, or rejects if an error ocurrs

Since the same database cannot be migrated twice simultaneously, the database name and target schema version should be enough to identify the connection opening request that triggered the migration.
