# THIS PAGE IS CURRENTLY BEING WRITTEN

Indexed-db.es6 provides simple methods for manipulating single records. The methods are based on the native IndexedDB API.

The `database` variable in all code examples is an opened database connection created using the `DBFactory.open(...)` method as described in the [Defining database schema](Defining-database-schema) page.

Note that the methods described here (and all methods for operations within a transaction) return [`PromiseSync`](https://github.com/jurca/indexed-db.es6/blob/master/es6/PromiseSync.js) instances, not instances of the native `Promise` API, due to the limitations of the native IndexedDB API.

# Fetching records

Single records can be fetched using the `get()` method:

```javascript
let objectStore = database.getObjectStore("fooBar")
objectStore.get(primaryKeyOrKeyRange).then((record) => {
  // do something with the record
  // the record is undefined if the record does not exist
}).catch((error) => {
  // something went wrong
})
```

When a key range is used, the method resolves to the first record matching the range.

Since it is impossible to tell between the record existing and being `undefined` and the record not existing, it is recommended to use the `exists()` method to test record existence instead.
