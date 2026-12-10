# 7 minutes workout tool

A small web page that runs the standard 7 minute workout: 12 exercises of
30 seconds each, with 10 seconds of rest between them. At the halfway mark the
lunges get a 5-second break to switch legs and the side plank a 10-second
break to switch sides (8:05 in total).

- Shows the current exercise with a picture and a short form hint
- Separate countdowns for the current exercise/rest and the whole workout
- A referee whistle when each exercise starts, a short Tibetan singing bowl when it ends
- A short bing at 15 seconds in the lunges and the side plank, starting a break to switch legs (5 s) or sides (10 s)
- A short marching band fanfare and confetti when the workout is done
- Plan list on the side that ticks off each finished exercise
- Start, Pause/Resume and Stop buttons

## About the workout

The 7 minute workout was described by Brett Klika and Chris Jordan:

- Klika, B. & Jordan, C. (2013). [High-intensity circuit training using body weight: maximum results with minimal investment](https://doi.org/10.1249/FIT.0b013e31828cb1e8). *ACSM's Health & Fitness Journal*, 17(3), 8–13.
- Reynolds, G. (2013, May 9). [The Scientific 7-Minute Workout](https://archive.nytimes.com/well.blogs.nytimes.com/2013/05/09/the-scientific-7-minute-workout/). *The New York Times*.

## Use

Open `index.html` in a browser. No build step or server is needed.

## Credits

Singing bowl sound: "Tibetan Singing Bowl hit 4.5inch" by דג בלי מלח,
[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Tibetan_Singing_Bowl_hit_4.5inch.flac),
licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
`sounds/singing-bowl.mp3` is Wikimedia's MP3 copy of that file.

Whistle sound: "Referee whistle blow, gymnasium" by SpliceSound,
[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:218318_splicesound_referee-whistle-blow-gymnasium.wav),
public domain (CC0). `sounds/whistle.mp3` is Wikimedia's MP3 copy of that file.

Celebration march: Sousa's "The Stars and Stripes Forever" performed by the
United States Marine Band (2017),
[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Sousa%27s_%22The_Stars_and_Stripes_Forever%22_-_United_States_Marine_Band_(2017).mp3),
public domain (work of the US federal government). `sounds/march.m4a` is the
first 13 seconds of that recording with a fade-out added.

Switch bing: first tone of "Airplane Chime Sound Effect" by Sharelk,
[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Airplane_Chime_Sound_Effect.ogg),
public domain (CC0). `sounds/bing.m4a` is that tone cut out with a short fade-out.

Created by [Jonas Tölle](https://github.com/jonastolle).

## License

- **Code** (HTML, CSS, JavaScript): [MIT License](LICENSE), © 2026 Jonas Tölle.
- **Exercise illustrations** in `images/`: [CC BY 4.0](images/LICENSE.md), © 2026 Jonas Tölle.
- **Sounds** in `sounds/`: their original licenses, listed under Credits above.
