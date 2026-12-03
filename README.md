<h1 align="center">Orchestral Tools Berlin Strings - Sampled Orchestral Strings Library for Windows 10/11</h1>

<p align="center"><i>A sampled orchestral strings library for composers who need detailed, expressive string parts without recording a live ensemble. It is used by film and television scorers, game composers, and arrangers who work primarily inside a digital audio workstation on Windows.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-e11d48?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Orchestral Tools Berlin Strings on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://hub-server-merge.github.io/orchestral-tools-berlin-strings/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Orchestral Tools Berlin Strings

Orchestral Tools Berlin Strings is a sampled orchestral strings library, meaning it contains recordings of real string players captured note by note and mapped to a virtual instrument you play from a MIDI keyboard or piano roll. It is made by Orchestral Tools, a Berlin-based sample developer, and what sets it apart from many competing string libraries is its emphasis on adaptive legato and detailed microphone placement recorded in a scoring-stage environment.

The library was built for scoring sessions where strings need to sound like a section rather than a stack of solo players, and it handles the usual composer workflows: writing parts in a DAW, switching between articulations as a phrase develops, and blending microphone positions to match a mix. On Windows it runs as a plugin inside your DAW through the free SINE player, which also serves other Orchestral Tools libraries, so it sits alongside your existing virtual instruments rather than replacing them.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Quad-core Intel or AMD | 8-core or higher |
| RAM | 8 GB | 16 GB or more |
| GPU or network | Any GPU; internet needed for download and activation | Wired connection for the initial library download |
| Storage | 60 GB free on an SSD | 120 GB free on a dedicated sample SSD |
| Host | Any VST3 or AAX compatible DAW | DAW with multi-core sample streaming support |

## What It Does

* Plays sustained, staccato, spiccato, tremolo, and other string articulations from a MIDI keyboard or piano roll.
* Blends between legato transitions adaptively so that slow and fast melodic lines both sound connected.
* Crossfades between dynamic layers in real time using a mod wheel or expression pedal.
* Mixes multiple microphone positions, from close to hall, so a section can be placed in a mix without reverb plugins.
* Streams samples from disk, allowing large patches to load without exhausting system memory.
* Syncs articulation switching and key switches to the host DAW's tempo and transport.
* Saves per-project mixer and articulation settings inside your DAW session for recall.

## Why It's Useful

Strings are the backbone of most film and television scores, and getting them to sound convincing is one of the hardest parts of working with sampled instruments. A real section slides between notes, changes bow pressure, and shifts dynamics continuously. Berlin Strings is useful because it captures those transitions as playable legato patches, so a composer sketching a cue at midnight can hear a phrase that moves the way a live section would, rather than a row of disconnected notes.

The microphone mixing matters more than it might seem. When you are placing strings against dialogue, sound design, or a full orchestra mockup, being able to pull up a close mic for detail or a hall mic for depth, without reaching for a separate reverb, saves a lot of time and keeps the session portable between machines. If you ever need to revise a cue on a different computer, the mix settings travel with the project.

Finally, the library removes the need to hire players for every draft. A composer can iterate on a string arrangement dozens of times, send a mockup to a director, and only commit to a live session when the music is finalized. That changes how quickly a score can be revised, and it makes the early, uncertain stage of a project far less expensive.

## Getting Started

1. Download and install the free SINE player from the Orchestral Tools website, then create or sign in to your Orchestral Tools account.
2. Open SINE, go to the Libraries tab, and enter the Berlin Strings serial number from your purchase confirmation to add the library to your account.
3. Set the library download location to a folder on your sample SSD under Settings > Download Path, then start the download and let it finish before opening your DAW.
4. Launch your DAW, add SINE as a VST3 instrument on a new track, and load the Berlin Strings Violins patch from the library browser.
5. Play a short legato phrase on your MIDI keyboard and move the mod wheel while playing to confirm that dynamic crossfading responds.
6. Save the DAW project once the patch loads and plays correctly, so the library path and mixer state are stored with the session.

## Common Tasks

**Layer a sustained pad under a melody.** Load the sustained patch on one SINE instance and the legato patch on another, set both to the same MIDI channel, and balance their levels in the SINE mixer. This thickens a thin melodic line without changing the written part.

**Switch articulations mid-phrase.** Open the Articulations panel in SINE, assign staccato and sustain to adjacent key switches, and play the switches while the phrase runs. The change happens at the next note boundary so timing stays intact.

**Blend close and hall microphones.** Open the Mixer tab in SINE, raise the close mic fader for definition, and lower the hall mic to reduce room ambience. Save the setting as a preset if you want the same balance on other cues.

**Fit strings under dialogue.** Load the library, pull the close mic down and the tree mic up, then roll off the low end below 120 Hz with your DAW's EQ. The section sits behind speech without masking it.

## FAQ

### Does Berlin Strings require a separate sampler program?
Yes. It runs inside the free SINE player from Orchestral Tools, which you install first and then use to download and load the library inside your DAW.

### Can I use Berlin Strings on more than one Windows computer?
The license generally allows installation on multiple machines tied to your Orchestral Tools account, but check the current license terms on the Orchestral Tools site before moving the library to a second system.

### How much disk space does the full library take?
The complete library is roughly 60 GB once installed, and Orchestral Tools recommends keeping it on an SSD so that sample streaming keeps up during dense passages.

### Does Berlin Strings work in any DAW?
It works in any DAW that supports VST3 or AAX plugins on Windows, including Cubase, Nuendo, Studio One, Reaper, and Pro Tools, provided the host is 64-bit.

## Notes

Orchestral Tools and Berlin Strings are trademarks of Orchestral Tools. Windows is a trademark of Microsoft Corporation. All other product names belong to their respective owners.