HTTP API that accepts search queries and serves sets of lexicon entries. Also accepts update requests of lexicon entries. The server calls the a DB API (dbapi.go) that in its turn calls an SQL database.

---

$BASE_URL: the URL to the lexserver (in JavaScript, this can be obtained for instance by a call to `window.location.origin`). When run locally, `$BASE_URL` might look like this: `http://localhost:8787`


---

**List the existing lexica of the database**

    listlexicons

    $BASE_URL/lexicon/listlexicons


Returns a JSON string with a list of lexicons (database id, name, symbol set name).

**Create/name/update a new lexicon and symbol set**

    admin/insertorupdatelexicon

Example: create a new lexicon (`id=0` is not required), with name `sv.se.nst` and a symbol set called `nst-SAMPA`:

    $BASE_URL/admin/insertorupdatelexicon?id=0&name="sv.se.nst"&symbolsetname="nst-SAMPA"

The lexicon name will be down-cased.

To update the name of a lexicon or its symbol set, add the database id of the lexicon:


    $BASE_URL/admin/insertorupdatelexicon?id=19&name="sv.se.nst.v1"&symbolsetname="nst-SAMPA.v1"


Note that this only defines the lexicon, no entries or other data have been added (a lexicon may be empty).

**Delete an empty lexicon**

    /admin/deletelexicon


Example: delete (empty) lexicon with database id 16: 

    $BASE_URL/admin/deletelexicon?id=16

If the lexicon contains entries, an error will be returned.


**Delete a complete lexicon, with database id 12:**

    admin/superdeletelexicon

    $BASE_URL/admin/superdeletelexicon?id=12`

This call may take several seconds.


**Lexicon statistics**

    lexicon/stats

Request statistics for lexicon with database id 20:

    $BASE_URL/lexicon/stats?id=20


Returns JSON string representing the [[dbapi.LexStats struct|https://godoc.org/github.com/stts-se/pronlex/dbapi#LexStats]]. Currently, the only information returned is the lexicon id, the number of entries of the lexicon and the frequencies of the different entry statuses. 

Example:


    {
       lexiconId: 1,
       entries: 927167,
       statusFrequencies: [
          "imported	927167"
       ]
    }

(In the above example, there are 927167 entries and all have the same status, "imported".)

**Upload lexicon text file to lexicon server**

     
      /admin/lexiconfileupload
      method: POST

      params: 
       lexicon_id
       lexicon_name
       symbolset_name
       upload_file



**Export lexicon to a text file**

     admin/exportlexicon
   
     param: lexicon db id
   
     admin/exportlexicon?id=3 

this call returns the resulting file name of download server area. The export file can be retrieved using the `download` call.


**Download file**

    download
    
    param: file

where `file` is the name of a local file on the server's download area:


     $BASE_URL/download?file=sv.se.nst.txt.gz


(returns error if the file does not exist on the server)