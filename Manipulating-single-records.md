# THIS PAGE IS CURRENTLY BEING WRITTEN

Indexed-db.es6 provides simple methods for manipulating single records. The methods are based on the native IndexedDB API.

The `database` variable in all code examples is an opened database connection created using the `DBFactory.open(...)` method as described in the [Defining database schema](Defining-database-schema) page.

Note that the methods described here (and all methods for operations within a transaction) return [`PromiseSync`](https://github.com/jurca/indexed-db.es6/blob/master/es6/PromiseSync.js) instances, not instances of the native `Promise` API, due to the limitations of the native IndexedDB API.
