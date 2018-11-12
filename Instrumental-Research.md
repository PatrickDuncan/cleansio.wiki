## Description

Music is a combination of different sounds to exude harmony and emotions. Sounds can be from any source, but lyrics are only related to the voice.

We are currently passing unadulterated music snippets into Google Cloud Speech (GCS) and the accuracy is unsatisfactory. We believe that a major cause is the background instrumentals, GCS is expecting only a voice.

## Research

I will be testing the following songs:
* [...Baby One More Time by Britney Spears](https://genius.com/Britney-spears-baby-one-more-time-lyrics)
* [Billie Jean by Michael Jackson](https://genius.com/Michael-jackson-billie-jean-lyrics)
* [Lose Yourself by Eminem](https://genius.com/Eminem-lose-yourself-lyrics)
* [Royals by Lorde](https://genius.com/Lorde-royals-lyrics)
* [Starboy by The Weeknd](https://genius.com/The-weeknd-starboy-lyrics)

### ...Baby One More Time

**Chorus from Genius**
```
My loneliness is killing me
(And I) I must confess I still believe (still believe)
When I'm not with you, I lose my mind
Give me a sign
Hit me baby one more time
```

**Chorus from [Original](https://www.youtube.com/watch?v=OBq3Cjpt2YM) using Cleansio v0.5.0**
```
```

**Chorus from [Vocals](https://www.youtube.com/watch?v=82lbiwj0s2g) using Cleansio v0.5.0**
```
01/06: my loneliness is killing me
04/06: give me some
05/06: baby baby
```

### Billie Jean

**Verse 1 from Genius**
```
She was more like a beauty queen from a movie scene
I said, "Don't mind, but what do you mean, I am the one
Who will dance on the floor in the round?"
She said I am the one who will dance on the floor in the round

She told me her name was Billie Jean
As she caused a scene
Then every head turned with eyes that dreamed of being the one
Who will dance on the floor in the round
```

**[Original](https://www.youtube.com/watch?v=Zi_XLOBDo_Y) using Cleansio v0.5.0**
```
08/10: Phantoms ice cream
```

**[Vocals](https://www.youtube.com/watch?v=jlqFwVKexQk) using Cleansio v0.5.0**
```
01/10: she was more like a beauty queen from a movie scene
02/10: she don't matter what do you mean no
03/10: little one
04/10: is around
05/10: I have no one who dance
06/10: is it round
07/10: show me the names of Billie Jean
08/10: sing
09/10: what the hell
```

### Lose Yourself

**Verse 1 from Genius**
```
Yo! His palms are sweaty, knees weak, arms are heavy
There's vomit on his sweater already: Mom's spaghetti
He's nervous, but on the surface he looks calm and ready
To drop bombs, but he keeps on forgetting
What he wrote down, the whole crowd goes so loud
He opens his mouth, but the words won't come out
He's choking, how? Everybody's joking now
The clock's run out, time's up, over—blaow!
Snap back to reality, ope there goes gravity, ope
There goes Rabbit, he choked, he's so mad but he won't
Give up that easy, no, he won't have it, he knows
His whole back's to these ropes, it don't matter, he's dope
He knows that but he's broke, he's so stagnant, he knows
When he goes back to this mobile home, that's when it's
Back to the lab again yo, this whole rhapsody
Better go capture this moment and hope it don't pass him
```

**Verse 1 from [Original](https://www.youtube.com/watch?v=6Un9HLDCTCs) using Cleansio v0.5.0**
```

```

**Verse 1 from [Vocals](https://www.youtube.com/watch?v=T8a-4WOaBK4) using Cleansio v0.5.0**
```
01/10: yo his palms are sweaty knees weak arms are heavy there's vomit
02/10: already he's nervous
07/10: daddy's home
```

### Royals

**Pre-chorus from Genius**
```
But every song's like gold teeth, Grey Goose, trippin' in the bathroom
Bloodstains, ball gowns, trashin' the hotel room
We don't care; we're driving Cadillacs in our dreams
But everybody's like Cristal, Maybach, diamonds on your timepiece
Jet planes, islands, tigers on a gold leash
We don't care; we aren't caught up in your love affair
```

**Pre-chorus from [Original](https://www.youtube.com/watch?v=nlcIKh6sBtc) using Cleansio v0.5.0**
```
01/06: but every song's like gold teeth Grey Goose
02/06: ball gown
03/06: we're driving Cadillacs in our dreams
04/06: everybody's like Cristal Maybach diamonds on your timepiece
06/06: we aren't caught up in your love affair
```

**Pre-chorus from [Vocals](https://www.youtube.com/watch?v=c_FLRHOyTaU) using Cleansio v0.5.0**
```
01/06: but every song's like gold teeth Grey Goose Trippin
02/06: bloodstains ball gowns trashin the hotel
03/06: driving Cadillacs in our dreams
04/06: bodies like Cristal Maybach diamonds on your timepiece jet
05/06: Island Style
06/06: we aren't caught up in your love affair
```

### Starboy

**Pre-chorus from Genius**
```
House so empty, need a centerpiece
20 racks a table cut from ebony
Cut that ivory into skinny pieces
Then she clean it with her face man I love my baby
You talking money, need a hearing aid
You talking bout me, I don’t see the shade
Switch up my style, I take any lane
I switch up my cup, I kill any pain
```

**Pre-chorus from [Original](https://www.youtube.com/watch?v=dMMUH_ZpbB0) using Cleansio v0.5.0**
```
01/05: does the ones we need to send it to you
```
**Pre-chorus from [Vocals](https://www.youtube.com/watch?v=9bRJcGj6bNQ) using Cleansio v0.5.0**
```
01/05: who wins in a descendants
02/05: skinny pig
03/05: you talkin money
04/05: Connecticut
```

## Conclusion

Based on my findings above removing the instrumentals always improves the accuracy from Google Cloud Speech. However, the accuracy is still not high enough to confidently censor out all explicit words from a song. We will have to use this and other methods to improve the accuracy.