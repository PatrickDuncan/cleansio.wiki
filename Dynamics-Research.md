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

### SICKO MODE by Travis Scott (Verse 3 by Drake)

Increase the loudness at all will result in clipping.

* [Audio](https://www.youtube.com/watch?v=d-JBBNg8YKs)

**Lyrics from [Genius](https://genius.com/Travis-scott-sicko-mode-lyrics)**
```
Like a light, ayy
Slept through the flight, ayy
Knocked for the night, ayy, 767, man
This shit got double bedroom, man
I still got scores to settle, man
I crept down the block (Down the block)
Made a right (Yeah, right)
Cut the lights, (Yeah, what) paid the price (Yeah)
N****s think it's sweet, (Nah, never) it's on sight (Yeah, what?)
Nothin' nice, (Yeah) baguettes in my ice (Aw, man)
Jesus Christ, (Yeah) checks over stripes (Yeah)
That's what I like, (Yeah) that's what we like (Yeah)
Lost my respect, you not a threat
When I shoot my shot, that shit wetty like I'm Sheck (Bitch!)
See the shots that I took, (Ayy) wet like I'm Book (Ayy)
Wet like I'm Lizzie
I be spinnin' Valley, circle blocks 'til I'm dizzy (Yeah, what?)
Like where is he? (Yeah, what?)
No one seen him (Yeah, yeah)
I'm tryna clean 'em (Yeah)
```

**Default Volume**
```
01/13: she's in love with who I am back in highschool I used to bus it to the dance
02/13: guy hit the feo with doubles in my hands I did have Isaiah 30
03/13: that was till I land how many out like a light
04/13: Lego like they slept through the flight. For the night
05/13: 7 Minutes. Double bedroom and I still got supposed to settle men are crap.
06/13: shmateo bright lights
07/13: biggest sticky sweet nothing nice
08/13: I stupid just ask I sent the checks over stripes
09/13: I like that's what we like
10/13: when I shoot my shot that's your wedding like I'm sexy the shots that I took
11/13: wet wet like a beast
12/13: Turlock busy
```

**8 dB Louder ⬆️**
```
01/13: she's in love with who I am back in highschool I used to bus it to the dance
02/13: guy hit that every year with doubles in my hands I didn't have as a 30
03/13: when should I learn how they like sunlight take
04/13: sexy like they slept with a 5-page not for the night
05/13: 7 Minutes. Double bedroom and upstairs ask for the settlement
06/13: production 800 bright lights
07/13: sticky sweet nothing nice
08/13: I saw Jesus Christ you have to check so much stripes
09/13: polite polite
10/13: when I shoot my shot that your wedding like I'm sexy
11/13: Lego built
12/13: still on Kizi
```

**8 dB Quieter ⬇️**
```
01/13: she's in love with who I am back in highschool I used to bus it to the dance
02/13: guy hit the feo with doubles in my hands I did have Isaiah 30
03/13: how was July land how many out like a light
04/13: I slept through the flight. For the night
05/13: 7 Minutes. Double bedroom and I still got scored the settlement of crap.
06/13: 80 Bright Lights
07/13: make a sticky sweet nothing nice
08/13: Jesus Christ checks over stripes
09/13: I like that's what we like lost my respect
10/13: when I shoot my shot that should wedding like I'm sexy the shots that I took
12/13: that's too long busy
```

**16 dB Quieter ⬇️⬇️**
```
01/13: she's in love with who I am back in highschool I used to bus it to the dance
02/13: I hit that every year with doubles in my hands I did have Isaiah 30
03/13: I was just saying how many out like a light
04/13: I slept through the flight. For the night
05/13: 7 Minutes. Double bedroom and I still got some of the settlement.
06/13: 80 Bright Lights
07/13: biggest biggest sweet nothing nice
08/13: Jesus Christ Chex silver stripes
09/13: that's what we like lost my respect
10/13: when I shoot my shot that should wedding like on shexy the shots that I took
11/13: wet wet like a beast
12/13: busy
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