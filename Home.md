# TODO / Norwegian use case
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


----

select entry.strn, lemma.strn from entry left join lemma2entry on lemma2entry.entryid = entry.id left join lemma on lemma.id = lemma2entry.lemmaid;
