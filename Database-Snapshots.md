A few general remarks:
* A snapshots is a kind of read-only database, so it can be used as a database.
* It works with copy-on-write (CoW) semantics, so creating it is instant while maintaining it is costly, cause every change in the source database needs to trigger a copy to the snapshot.
* The snapshot works on the data pages (8KB) level, so entire pages are copied, not just individual records.
  * It always tries to copy the least amount of pages.
  * Sometimes, it needs to copy the entire table, e.g. when a column is dropped. Otherwise, the data would be lost.
