# TODO / Use case
* Import function
* Validation
* Synthesize transcriptions
* G2P
* De-/recompounding for automatic transcriptions
* Status with timestamp
* Comments (with timestamp?)
* Search box (OK with like instead of regexp implementation?)
* Improved search: 
   * instead of Query struct: list of operators/operands of a few kinds (search criteria)
   * add "not" to negate search criteria
* Export function
* Easy installation
* ... and editor/entry list/admin gui, etc

# Components/functionality

[Database](https://github.com/stts-se/pronlex/wiki/Database)

[Admin GUI](https://github.com/stts-se/pronlex/wiki/Admin-GUI)

[User GUI](https://github.com/stts-se/pronlex/wiki/User-GUI)

[Validation](https://github.com/stts-se/pronlex/wiki/Validation)

[HTTP server](https://github.com/stts-se/pronlex/wiki/HTTP-server)

----

# General

* Add a few more publicly available pronunciation dictionaries (currently only a Swedish one): British English, American English and perhaps Norwegian and Danish. 
* Convert transcriptions of existing lexica (e.g. NST: insert phoneme delimiter, etc. Cf existing internal Scala code) 
* Add lexicon data to repo.
* Define a text format for importing and exporting lexica  
* Implement the symbolset(-mapper) for the new Go environment


# Lexicon data
 
## CMU dict, initial setup (should only be done once)
US English lexicon http://www.speech.cs.cmu.edu/cgi-bin/cmudict 2016-08-23
 1. Downloaded lexicon file `cmudict-0.7b`
 2. Converted `cmudict-0.7b` to `cmudict-0.7b.utf8` using the following command (or similar):
    
    `$ iconv -f LATIN1 -t UTF-8 cmudict-0.7b > cmudict-0.7b.utf8`

 3. Converted file to Wikispeech format using `go` package `pronlex/convertCMU2WS`:

    `$ go run convertCMU2WS.go cmudict-0.7b.utf8 > cmudict-0.7b-ws.utf8`

 4. Uploaded `cmudict-0.7b-ws.utf8` to git: `lexdata/en-us/cmudict/`


----
