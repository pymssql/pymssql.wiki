|        | Linux | Windows | OSX 10.8 |
|--------|-------|---------|----------|
| source | x     | x       | x        |
| wheel  |       | x       | x        |
| egg    |       | x       | x        |
| exe    |       | x       |          |
|        |       |         |          |

## Notes on the above

* we only need one source package, extension doesn't matter.  I don't think there is a reason to have a .zip, .tgz, and .bz2.
* for each non-source package, we need to build for CPython 2.6, 2.7, 3.3, and 3.4.