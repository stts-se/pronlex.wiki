# Lexicon data
 
## CMU dict, initial setup (should only be done once)
US English lexicon http://www.speech.cs.cmu.edu/cgi-bin/cmudict 2016-08-23
 1. Downloaded lexicon file `cmudict-0.7b`
 2. Converted `cmudict-0.7b` to `cmudict-0.7b.utf8` using the following command (or similar):
    
    `$ iconv -f LATIN1 -t UTF-8 cmudict-0.7b > cmudict-0.7b.utf8`

 3. Converted file to Wikispeech format using `go` package `pronlex/convertCMU2WS`:

    `$ go run convertCMU2WS.go cmudict-0.7b.utf8 > cmudict-0.7b-ws.utf8`

 4. Uploaded `cmudict-0.7b-ws.utf8` to git: `lexdata/en-us/cmudict/`


