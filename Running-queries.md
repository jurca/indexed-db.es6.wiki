# Running queries

Indexed-db.es6 comes with a built-in query engine allowing you to run complex queries on your database instead of having to resolve to using only the low-level APIs. The query engine uses a cost-based query optimizer to run the queries at the best possible performance.

The `database` variable in all code examples is an opened database connection created using the `DBFactory.open(...)` method as described in the [Defining database schema](Defining-database-schema) page.

## Fetching records

Probably the easiest way to fetch records usign a query is as follows:

```javascript
database.getObjectStore("fooBar").query().then((records) => {
  // do something with the array of fetched records
  // note that the out-of-line primary keys cannot be accessed like this
}).catch((error) => {
  // something went wrong, see the description of the error for
  // details
})
```

The query can be filtered:

```javascript
database.getObjectStore("fooBar").query(someFilter).then((records) => {
  // do something with the records
})
```

...and sorted:

```javascript
database.getObjectStore("fooBar").query(someFilter, [
  "mainCategory",
  "!meta.lastUpdate"
]).then((records) => {
  // do something with the records
})
```

The `!` prefix is used to reverse the order of the records. The sorting can also be specified as a string if the records should be sorted by a single field path. Another option for sorting the records is providing a comparator function compatible with the `Array.prototype.sort()` method:

```javascript
database.getObjectStore("fooBar").query(null, (record1, record2) => {
  return record2.age - record1.age
}).then((records) => {
  // do something with the records
})
```

Here we used `null` to specify that no filtering should be applied. Notice that the comparator cannot access out-of-line primary keys.

Finally, there are some short-hands for sorting the records by their primary keys:

- `CursorDirection.NEXT` or `NEXT` from the `object-store/CursorDirection` module, `null` or "next" for the ascending order.
- `CursorDirection.PREVIOUS` or `PREVIOUS` from the `object-store/CursorDirection` module, "prev" or "previous" for the descending order.

Note that because of these shorthands you need to wrap the sorting field path in an array if you need to sort by the `next`, `prev` or `previous` field of your records, like this:

```javascript
database.getObjectStore("fooBar").query(
  null,
  ["next"]
).then((records) => {
  // records will be sorted by the field named "next"
})
```

Last but not least, you can specify the starting (0-based) offset of the first record to be matched by the query:

```javascript
database.getObjectStore("fooBar").query(
  null,
  null,
  5
).then((records) => {
  // the first 5 records have been skipped
})
```

...and you can specify the maximum number of records the query should match:

```javascript
database.getObjectStore("fooBar").query(
  null,
  null,
  0,
  3
).then((records) => {
  // at most 3 records will be in the records array
})
```
