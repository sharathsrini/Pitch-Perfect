<p align="center"><img src="assets/banner.svg" width="100%" alt="Pitch Perfect: Record your voice and play it back as a chipmunk or Darth Vader"></p>

> *A learning project from 2016, kept for reference and no longer maintained. Newer work is on [the project map](https://sharathsrini.github.io/map/).*

Record a few seconds of your voice, then play it back through six effects.

<table>
<tr><td width="60%" align="center"><img src="Pitch%20Perfect/Pitch%20Perfect/Assets.xcassets/Snail.imageset/Snail%20Filled.png" width="100%" alt="Slow"><br><sub>Slow</sub></td><td width="60%" align="center"><img src="Pitch%20Perfect/Pitch%20Perfect/Assets.xcassets/Rabbit.imageset/Running%20Rabbit.png" width="100%" alt="Fast"><br><sub>Fast</sub></td><td width="60%" align="center"><img src="Pitch%20Perfect/Pitch%20Perfect/Assets.xcassets/chipmunk.imageset/Nut.png" width="100%" alt="High pitch"><br><sub>High pitch</sub></td><td width="60%" align="center"><img src="Pitch%20Perfect/Pitch%20Perfect/Assets.xcassets/Darth%20Wader.imageset/Star%20Wars.png" width="100%" alt="Low pitch"><br><sub>Low pitch</sub></td><td width="60%" align="center"><img src="Pitch%20Perfect/Pitch%20Perfect/Assets.xcassets/echo.imageset/Bat%20Filled.png" width="100%" alt="Echo"><br><sub>Echo</sub></td><td width="60%" align="center"><img src="Pitch%20Perfect/Pitch%20Perfect/Assets.xcassets/reverb.imageset/Lyre%20Filled.png" width="100%" alt="Reverb"><br><sub>Reverb</sub></td></tr>
</table>

### How it works

```mermaid
flowchart LR
    M["Microphone"] --> R["AVAudioRecorder<br/>.wav file"]
    R --> P["AVAudioPlayerNode"]
    P --> E["Effect unit<br/>TimePitch · Delay · Reverb"]
    E --> O(["Speaker"])
```

Speed and pitch use `AVAudioUnitTimePitch` (rate and pitch in cents), echo uses `AVAudioUnitDistortion`'s multi-echo preset, and reverb uses `AVAudioUnitReverb` with the cathedral preset.

Open `Pitch Perfect/Pitch Perfect.xcodeproj` in Xcode and run. Built for the Udacity iOS Developer course.

### Credits

The first project of Udacity's iOS Developer course. `PlaySoundsViewController+Audio.swift` and the images are Udacity's.

---

<sub>By <a href="https://github.com/sharathsrini">Sharath Srinivasan</a> · more work at <a href="https://sharathsrini.github.io">sharathsrini.github.io</a></sub>
