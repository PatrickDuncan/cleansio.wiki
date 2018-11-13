## Description
Dynamics is the volume level of music. This is a simple research topic that will determine if the volume of the snippet we're sending to Google Cloud Speech affects the accuracy of the response.

## Research

### Royals by Lorde (Pre-chorus)

Increasing by more than 9.513 dB will result in clipping.

* [Audio](https://www.youtube.com/watch?v=nlcIKh6sBtc)

**Lyrics from [Genius](https://genius.com/Lorde-royals-lyrics)**
```
But every song's like gold teeth, Grey Goose, trippin' in the bathroom
Bloodstains, ball gowns, trashin' the hotel room
We don't care; we're driving Cadillacs in our dreams
But everybody's like Cristal, Maybach, diamonds on your timepiece
Jet planes, islands, tigers on a gold leash
We don't care; we aren't caught up in your love affair
```

**Default Volume**
```
01/05: but every song's like gold teeth Grey Goose
02/05: ball gown
03/05: what everybody's like Cristal Maybach
05/05: we aren't caught up in your love affair
```

**8 dB Louder ⬆️**
```
01/05: but every song's like gold teeth Grey Goose trippin in the bathroom
02/05: ball gowns trashin the hotel
04/05: Shaun T's jet planes Islands
05/05: we aren't caught up in your love affair
```

**16 dB Louder ⬆️⬆️**
```
01/05: but every song's like gold teeth Grey Goose Trippin
03/05: Cadillacs in our dreams
04/05: antique jet planes Islands
05/05: we aren't caught up in your love affair
```

**8 dB Quieter ⬇️**
```
03/05: everybody's like Cristal Maybach
05/05: we aren't caught up in your love affair
```

**16 dB Quieter ⬇️⬇️**
```
05/05: we aren't caught up in your love affair
```

## Conclusion

Surprisingly, the volume greatly affects the accuracy. Increasing the volume improved the accuracy up until the sound started clipping. Lowering the volume decreased the accuracy.

## Next Steps

If we plan on modifying the loudness of the file we will first have to figure out if it is loud enough.
Here are a few links to reference in the future:
* http://pymedia.org/docs/pymedia.audio.sound.html#Output-getVolume
* https://stackoverflow.com/questions/6170548/using-python-to-measure-audio-loudness
* https://stackoverflow.com/a/2630569/9335095
* https://pypi.org/project/pyloudnorm/