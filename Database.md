The database component comprises an SQL database and a database API for searching for and updating lexicon entries.


Currently the dabase is Sqlite3, but since this has no built in support for regular expressions, we should probably move to Postresql. (In Sqlite3, you can call external regular expression libraries if you add such a function call of your own, but then you have support this dependency.) 

The database API is written i Go, and sits behind an HTTP server.

----
* Test whether https://github.com/dlclark/regexp2 would speed up Sqlite3 regexp search?
* Statistics
* Batch validation
* Admin: 
  * load lexicon from file
  * rename lexicon
  * create symbol set table
* Report lexical coverage of some text/set of words
* Key/value tags
* Word types: full, start, mid, end
* Comments on entries (or use key/value tag?)
* Comments on transcriptions (or use key/value tag?)