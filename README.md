# Glyph Audio

Glyph Audio changes voices, separates instruments and prepares soundtracks for Glyph Cinematic. The Windows studio processes local recordings on the PC.

![Glyph Audio Studio with a saved voice, a video and two output tracks](images/conversion.png)

## Save a voice for another take

In **Voice clone**, choose 3–30 seconds with one clear voice. Give the profile a name and choose **Save voice**. The name stays in the **Saved voices** dropdown after you restart Glyph Audio.

![Glyph Audio selecting six seconds from a synthetic narration clip](images/voice.png)

For a new line of dialogue, select the name and type a script. For an existing performance, choose **Voice conversion** and load a recording. Conversion follows the timing of the original performance.

## Direct the next take

Glyph Audio keeps the performance direction separate from the spoken line. Select a voice and enter the dialogue. Under **Output → How should it sound?**, choose **Happy**, **Sad** or **Excited**, or describe a delivery in English. **Natural** clears the direction for this take.

![Glyph Audio reading a request for a happy, slightly slower and softer take under Output](images/delivery.png)

Try **“Like I just won a race, but a little slower.”** The local interpreter picks Excited and reduces the speed by 7%. The summary below the box shows the interpretation before rendering. Change it for another take with the same saved voice.

Voice conversion keeps the timing of the original recording and applies the tone to the voice before mixing it with the background. Each direction covers one take. If the mood changes halfway through a scene, generate the two lines separately.

## Listen to the voice and the mix

With background audio enabled, Glyph Audio exports the converted mix and an isolated voice. In this four-second synthetic test, the pause near the end lines up across both waveforms.

![Glyph Audio Library with two waveforms and individual video controls](images/library.png)

Choose **Use in video** on either track to select different footage, place the sound at a start time and mix or replace the existing soundtrack. **Send to Cinematic** copies the track and its associated movie, when available, to **Imports → Glyph Audio**. Open the MKV in Glyph Cinematic to start a new edit.

## More tools

- **Vocal split** separates a voice from its backing track.
- **Four stems** produces vocals, drums, bass and other instruments.
- **Speech cleanup** reduces noise in dialogue.
- **Library** supports waveform playback and WAV, FLAC and MP3 exports.

## Test scope

These screenshots show synthetic speech and a test video. Automated checks verified saved voice selection after restart, speech generation, two-track conversion and video import. The four-second source and both tested MKVs had matching picture-stream hashes.

Conversion processes all voices on the first audio track. A clear single speaker gives the model a cleaner reference. Overlapping dialogue and dense mixes can leave audible traces of other voices. Use voices and recordings you have permission to process and identify synthetic dialogue when sharing it.

[Engine credits](CREDITS.md) · [Project history](HISTORY.md)
