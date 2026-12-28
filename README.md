# Bagh Bangla

A small web app that teaches Bangla to complete beginners who speak English. "Bagh" means tiger.

- Six stops around Bangladesh, with short lessons on words and sentences
- A 14-step course on the Bangla letters
- Audio for every word, sentence and letter
- Points, a day streak and stamped tickets

Progress is saved in the learner's own browser. A backup code at the bottom of the Journey page moves it to another device.

## Files

- `index.html`: the whole app. The course is near the top of the script, so words and sentences are easy to edit.
- `audio.json`: the audio clips, one per line (`t` is the Bangla text, `a` is an MP3 in base64).
- `icon.png`: the home screen icon.

There is no build step. To try it on a computer, run `python3 -m http.server` in this folder and open http://localhost:8000.

## Status

This is an early version. The Bangla and the audio have not yet been checked by a fluent speaker.

## Audio credits

The voice is computer-generated with [Piper](https://github.com/OHF-Voice/piper1-gpl), using the `bn_BD-google-medium` voice. That voice was trained on Google's Bangla recordings ([OpenSLR 37](https://www.openslr.org/37/), CC BY-SA 4.0) and the [CMU Indic](http://festvox.org/cmu_indic/) recordings from Carnegie Mellon University.
