HTTP API that accepts search queries and serves sets of lexicon entries. Also accepts update requests of lexicon entries. The server calls the a DB API (dbapi.go) that in its turn calls an SQL database.

---
$BASE_URL: the URL to the lexserver (in JavaScript, this can be obtained for instance by a call to `window.location.origin`). When run locally, `$BASE_URL` might look like this: `http://localhost:8787`

**Delete a complete lexicon, with database id 12:**

`$BASE_URL/admin/admin/superdeletelexicon?id=12`

This call may take a few seconds.

