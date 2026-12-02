# 🎵 Musinator

A small game that teaches kids to read music: **note names** for violin (treble clef) and piano (bass clef), and **counting beats** for notes and rests.

### ▶️ [Play it here: erikkallen.nl/musinator](https://erikkallen.nl/musinator/)

![Musinator screenshot](screenshot.png)

## How to play

Notes slide across the staff from left to right. Name each one before it reaches the red line.

- Type the letter **A–G**. For a sharp or flat, type **#** (or **s**) or **b** after it. For example, F♯ is `f` `#` and B♭ is `b` `b`.
- Or tap the right key on the piano.
- On a phone or tablet, tap the big letter buttons (A–G, ♯, ♭). It works in portrait and landscape.
- **Space** starts and pauses the game.

| | Points |
|---|---|
| ✅ Right answer | +10 |
| 😬 Note reaches the red line | −5, and its name is shown |
| ❌ Wrong answer | no points lost, but your 🔥 streak starts over |

Get **10 right** to finish a level. The 🎯 counter shows how far you are. After the 10th, no new notes appear: clear the ones still on the staff, and then the next level waits until you press **Start**. Notes move a little faster on each level.

## Modes

### 🎻 Treble clef (violin)
The violin on the right shows which string and finger plays each note. The levels follow the left hand in first position on the violin:

1. Open strings: G D A E
2. 1st and 2nd fingers
3. More fingers
4. Up high (to B5)
5. Sharps ♯
6. Flats ♭
7. All of them, faster

### 🎹 Bass clef (piano)
For the left hand, starting from C position:

1. C E G
2. All five notes of C position
3. Up to middle C
4. Down low
5. Ledger lines
6. Sharps ♯
7. Flats ♭
8. All of them, faster

### ✏️ Place it (treble or bass)
The other way around: a note **name** slides by, and you put it on the staff. Tap the right line or space, or press and drag (a faded note shows where it will land) and let go. Any octave counts. Sharps and flats are drawn for you, so you only need to find the line or space. If the name reaches the red line, the right spot is shown in red. It uses the same levels as the treble and bass modes.

### 🥁 Counting beats
Notes and rests slide by. Press **1–4** to say how many beats each one lasts, or **H** for ½ beat. There are on-screen buttons too.

1. Whole, half and quarter notes
2. Rests
3. Dotted halves and eighths
4. 3/4 time (a whole rest fills the whole bar, so here it's 3 beats)
5. 2/4 time

## USB / MIDI keyboard 🎹

Plug a keyboard or digital piano into the computer with USB, then click **Connect a USB / MIDI keyboard** on the start screen. After that:

- Play the note on the real keyboard instead of typing it. It has to be the right key in the right octave. If you hit the right note in the wrong octave, it says "too high" or "too low".
- In ✏️ place mode, play the named note in any octave.
- Pressing any key starts or continues the game, so the kids don't have to reach for the computer.

The browser asks permission the first time, and next visit it reconnects by itself. It works in Chrome, Edge and Firefox, but not Safari (no Web MIDI there), and it needs the https address.

## Hints

With **Hints** on, the next note to answer lights up on the piano and on the violin. Turn hints off once the notes are easy.

## Scores

Type your name in the **Your name** box. Musinator remembers each player's 🏆 best score and highest level for each mode, and next time starts them at the level they reached.

Scores are saved in the browser on that device, so a tablet and a laptop each keep their own.

## Running it yourself

It's a single `index.html` with no build step and no dependencies. Open it in any browser, or host the folder on any static host. This one runs on GitHub Pages.
