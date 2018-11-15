# Purpose
To determine how vocal pitch affects the recognition of lyrics, without anything else being altered.

# Materials
* Our Cleansio Python script
* A Python script which takes 2 files as input and prints the number of differences between the files as output, created by me
* [Free Online Pitch Shifter](http://onlinetonegenerator.com/pitch-shifter.html)
* [Genius Lyrics](https://genius.com/)

## Songs
* The song "Please Release Me", by Englebert Humperdinck (from my computer)
* The song "Ruby Tuesday", by Melanie (from my computer)

# Methods
1. Fetch the correct lyrics of the song.
2. Use the pitch shifter to shift the pitch of the song. I created 4 varieties:
* Shifted up 1 semitone
* Shifted up 2 semitones
* Shifted down 1 semitone
* Shifted down 2 semitones
3. Run Cleansio on each variation, producing Cleansio's guess at the lyrics.
4. Use the similarity script which I created to print the # of differences between the official lyrics and the lyrics as output by Cleansio.
5. Repeat steps 1-4 for each song which will be tested.

# Results

## Please Release Me - Englebert Humperdinck
He sings with a male baritone voice in the original song.

### Original
64 words difference (53.3333333333% difference).

### Down 2 semitones
The number of words which differed between the actual lyrics and Cleansio's output was 59 (49.1666666667% different).

### Down 1 semitone
The number of words which differed between the actual lyrics and Cleansio's output was 57 (47.5% different).

### Up 1 semitone
The number of words which differed between the actual lyrics and Cleansio's output was 57 (47.5% different).

### Up 2 semitones
The number of words which differed between the actual lyrics and Cleansio's output was 60 (50% different).

### Number of words in the original song
120

## Ruby Tuesday - Melanie Safka
She sings with a high pitch in the original song.

### Running Cleansio on the original song
117 words difference (63.5869565217% different).

### 2 semitones up
113 (61.4130434783% different)

### 1 semitone up
97 words difference (52.7173913043% different)

### 1 semitone down
107 (58.152173913% different)

### 2 semitones down
110 differences (59.7826086957% different)

### Number of words in the original song
184

# Discussion
In both trials, shifting the pitch of the entire song up or down by 1 semitone reduced the differences between the correct lyrics and our output. However, the only shift which reduced the difference for both songs was shifting the entire song 1 semitone up. 

# Future Work
More tests must be done to determine whether the shifting the entire song 1 semitone up consistently reduces the number of differences, and how shifting the song up or down by more than 2 semitones will affect the number of differences.