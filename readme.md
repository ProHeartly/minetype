![alt text](image.png)

# Minetype

```
Some back story: Soo I was looking/thinking of a idea for my next project and I came upon a reel which had project that made minecraft themed projects.. like converting something into the theme of minecraft and a idea struck on my head.. WHAT IF I MAKE MONKEY TYPE BUT in the theme of MINECRAFT.
```

Minetype is a **monkey-type** like typing game in the theme of **minecraft**, it uses vocab of minecraft toooo. It also has *animated* background, mineraft *font* and even ui **"inspired"** by minecraft.

## Tech stack:
for now it uses html, css and js.. **BUT** I'm thinking of adding whole backend and multiplayer things in future.


## Some pics:

![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)

As you can see, it has 4 mode in single-player;
25 words, 50 words, 30seconds and 60 seconds <br>
(I think names are enough to know what they are :D )

## Also some more detail:
* Words are chosen at random.
* Accuracy are calculated as:
$$\text{Accuracy (\%)} = \left( \frac{\text{Correct Keystrokes}}{\text{Total Keystrokes}} \right) \times 100$$
* Words Per Minute is calculated as:
$$\text{WPM} = \frac{\text{Total Correct Characters} / 5}{\text{Elapsed Time in Minutes}}$$
* Correct is calcualted as the no. of correctly typed words
* Error is calcualted as the no. of misspelled words

<br>

There is also a page which opens if you press other thing instead of single-player:
![alt text](image-5.png)

## How to play:

Just visit **[this](https://proheartly.github.io/minetype/)**. And you are ready to go!!

### Controls:
* Just normal keyboard for typing.
* tab for respawn aka restart/refresh.

## Local setupsss

Due to it being just plain html css and js, you can just host it locally in few stepsss:
* clone the repo: `https://github.com/ProHeartly/minetype.git`
* setup any local hosting like python server or any other service. For python, `python -m http.server` (on the same directory as the code)
* visit ` http://localhost:8000`

## AI-disclosure:
I have used minimal AI on this project rather I treated this as my learning project.. I did use AI here and there for bugs which I couldn't fix for a long period of time!