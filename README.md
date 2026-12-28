# Bagh Bangla

A small web app that teaches Bangla to complete beginners who speak English. "Bagh" means tiger.

- Twelve stops around Bangladesh: six on first words, then six that each teach one grammar idea
- Lessons that unlock in order, with a skip test for people who already know some Bangla
- Listening, sentence building, missing words, typing and short conversations
- Twelve short stories to hear or read, with questions, using two voices
- Explanations when an answer is wrong, and tap-a-word meanings
- A Practice page for reviews, mistakes, listening, speaking and stories
- Speaking practice in stops 1 to 6: record yourself and compare with the example. Recordings stay on the device.
- Timed reviews that bring words back after 1, 3, 7, 14, 30 and 60 days
- A 14-step course on the Bangla letters
- Audio for every word, sentence and letter
- Points, stamped tickets, and a day streak with freezes for missed days

Progress is saved in the learner's own browser. A backup code at the bottom of the Journey page moves it to another device.

## Files

- `index.html`: the whole app. The course is near the top of the script, so words and sentences are easy to edit.
- `audio.json`: the audio clips, one per line (`t` is the Bangla text, `a` is an MP3 in base64).
- `icon.png`: the home screen icon.

There is no build step. To try it on a computer, run `python3 -m http.server` in this folder and open http://localhost:8000.

## Status

This is an early version. The Bangla and the audio have not yet been checked by a fluent speaker. Stops 7 to 12, the stories and the mistake explanations are the newest and most need checking. To open every lesson at once, tick "Unlock all lessons" on the Words page.

## Audio credits

The voice is computer-generated with [Piper](https://github.com/OHF-Voice/piper1-gpl), using the `bn_BD-google-medium` voice. That voice was trained on Google's Bangla recordings ([OpenSLR 37](https://www.openslr.org/37/), CC BY-SA 4.0) and the [CMU Indic](http://festvox.org/cmu_indic/) recordings from Carnegie Mellon University.
