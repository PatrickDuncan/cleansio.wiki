[SoX](http://sox.sourceforge.net/) is a useful command-line program.

## Info Dump

**Convert to FLAC**
```
sox <INPUT> <OUTPUT>.flac
```

**Convert from Stereo to Mono**
```
sox <INPUT> <OUTPUT> remix 1,2
```

**Create a Snippet of a Song**
```
sox <INPUT> <OUTPUT> trim START_TIME =END_TIME
```