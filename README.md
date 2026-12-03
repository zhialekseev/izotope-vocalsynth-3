<h1 align="center">Izotope Vocalsynth 3 - Vocal Processing and Synthesis Plugin on Windows 10/11</h1>

<p align="center"><i>Izotope Vocalsynth 3 is a vocal processing and synthesis plugin that turns dry vocal takes into vocoded, harmonized, and pitch-shifted textures inside a DAW. It is made for music producers, sound designers, and anyone who treats the human voice as raw material.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a7ea4?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Izotope Vocalsynth 3 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://zhialekseev.github.io/izotope-vocalsynth-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Izotope Vocalsynth 3

Izotope Vocalsynth 3 is a vocal processing and synthesis plugin from iZotope, built around vocoder and talkbox engines, breath and pitch modulation, harmony generation, and MIDI sidechain control. Unlike a plain pitch-correction tool that smooths a performance, it reshapes the voice into new tones and layered harmonies while keeping the original take as the source. The plugin runs as a VST, VST3, AAX, or AU plugin inside a host, so it behaves like any other insert on a vocal track rather than standing alone as a separate application.

It was built for the case where a singer's recording is the starting point but not the final sound: you want a robotic vocoder line, a talkbox lead, or a stack of harmonies that follows the chords in your session. Vocalsynth 3 sits on a vocal track alongside your other plugins, receives MIDI from the host for sidechain pitch and harmony control, and works with the audio and MIDI clips you already have in your DAW on Windows 10 or 11.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Quad-core Intel or AMD | Six-core or higher Intel or AMD |
| RAM | 8 GB | 16 GB or more |
| GPU or network | Display supporting 1280x800; internet for activation | Display supporting 1920x1080 or higher |
| Storage | 1 GB free for plugin and presets | 2 GB free on an SSD |
| Host | VST3, VST2, or AAX 64-bit compatible DAW | Recent version of a VST3 or AAX 64-bit DAW |

## What It Does

* Converts an incoming vocal signal into vocoded or talkbox tones driven by a carrier and a modulator source.
* Generates harmony voices that follow MIDI notes sent from the host or a selected scale.
* Modulates pitch, breath, and formant content over time to reshape the character of a take.
* Accepts MIDI sidechain input so that harmony and vocoder pitch can be played from a keyboard or MIDI clip.
* Blends the processed voice with the dry signal using per-engine mix controls.
* Stores and recalls full setups as presets so a signature vocal sound can be reused across sessions.
* Reports input and output levels on a meter so you can set gain staging before printing.

## Why It's Useful

If you have ever tried to get a clean vocoder sound from a stock plugin, you know the pain: the words turn to mush, the pitch drifts, and the carrier source never quite lines up with the vocal. Vocalsynth 3 gives you a dedicated carrier and modulator path with level control on each, so you can dial in intelligibility without losing the robotic character, and hear what you are doing while you do it.

Harmony work is another place it saves time. Instead of recording a singer three or four times to build a stack, you can feed the lead vocal through the harmony engine, set the intervals or the scale, and play the chord changes from a MIDI track. That is a big deal when the singer is not in the room, when the deadline is tight, or when you want a harmony idea before committing to another take.

It also removes the risk of committing to a printed effect too early. Because the plugin processes live in the host, you can audition vocoder, talkbox, and pitched sounds on the same take, change your mind, and keep the dry vocal untouched underneath. That makes it easier to experiment without losing the original performance.

## Getting Started

1. Run the installer and let it place the VST3 and VST2 files in the default plugin folders, then rescan plugins in your DAW.
2. Activate the plugin with your iZotope account when the authorization window appears on first launch.
3. Insert Vocalsynth 3 on a vocal audio track and confirm the input meter moves when the singer or the clip plays.
4. Pick one engine in the main view, such as the vocoder, and choose a carrier source from the carrier selector.
5. If you want harmony or MIDI-driven pitch, arm a MIDI track in the host, route it to the plugin, and play a few notes to confirm the voices follow.
6. Set the output gain so the processed signal peaks near the same level as the dry vocal, then save the setup as a preset.

## Common Tasks

**Create a vocoder line from a vocal take.** Insert Vocalsynth 3 on the vocal track, select the vocoder engine, and set the carrier to a synth or the built-in source. Play the vocal and adjust the carrier and modulator levels until the words read clearly.

**Add harmony that follows your chord progression.** Enable the harmony engine, set the key and scale, and route a MIDI track to the plugin. Play the chord notes on the MIDI track and the harmony voices track them in real time.

**Shape breath and pitch on a single phrase.** Open the pitch and breath modulation controls and draw or automate movement over the phrase. Automate the depth from the host so the effect comes in only on the line you want to treat.

**Print a processed vocal for mixing.** Set the mix to fully wet, check the output meter, and use your DAW's freeze or bounce function to render the track. Keep the dry take muted but intact in case you want to revisit the settings later.

## FAQ

### Can I use Vocalsynth 3 without a MIDI keyboard?

Yes. The harmony engine can follow a scale or key you set inside the plugin, and vocoder pitch can be driven by the carrier source instead of live MIDI. A MIDI controller is only needed if you want to play notes in real time.

### Does the plugin work on a vocal track that already has other effects?

It does, but placement matters. Putting Vocalsynth 3 early in the chain gives the engines a cleaner input, while placing it after compression or saturation colors the result. Try both and keep whichever sounds right for the part.

### Can I run more than one instance in the same project?

Yes, each instance runs independently and can hold its own preset, engine choice, and MIDI routing. That lets you use one instance for a vocoder lead and another for a harmony stack on the same session.

### What happens to my settings if I move the project to another computer?

Presets saved through the plugin can be recalled on another machine with the same plugin installed and authorized. Host-specific automation and MIDI routing may need to be reconnected, so check those after opening the project.

## Notes

Izotope Vocalsynth 3 is a commercial plugin from iZotope, and iZotope and Vocalsynth are trademarks of their respective owner. Windows is a trademark of Microsoft Corporation. Feature availability and behavior may differ between plugin versions.