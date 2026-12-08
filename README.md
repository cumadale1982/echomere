<p align="center">
  <img src="docs/banner.png" alt="Echomere: clone your own voice on your own computer and hear any text spoken in it" width="100%">
</p>

<h1 align="center">Echomere</h1>

<p align="center">
  <b>Your own voice, on your own computer. Type any text and hear it spoken the way you speak.</b><br>
  Echomere learns your voice from a short guided reading or from recordings you already have, then reads anything you type in about 60 languages, turns whole books into audiobooks and dubs videos, all in your voice. Nothing is uploaded: recordings, voice models and every generated clip stay on your PC.
</p>

<p align="center">
  <a href="#installation"><img src="docs/badges/version.svg" alt="Version 1.4.2"></a>
  <img src="docs/badges/platform.svg" alt="Platform: Windows 10 and 11">
  <a href="#system-requirements"><img src="docs/badges/gpu.svg" alt="GPU: NVIDIA CUDA or processor only"></a>
  <a href="#speak-in-about-60-languages"><img src="docs/badges/languages.svg" alt="About 60 languages"></a>
  <a href="#private-by-design"><img src="docs/badges/privacy.svg" alt="100% offline"></a>
  <img src="docs/badges/built-by.svg" alt="Built by Echomere Studio">
</p>

<p align="center">
  <a href="#installation">Quick Start</a> ·
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#first-steps">First steps</a> ·
  <a href="#how-it-works-inside">How it works</a> ·
  <a href="#faq">FAQ</a>
</p>

## Installation

Echomere installs with one command. There is nothing to download by hand and no setup wizard to click through.

1. **Open PowerShell.** Press <kbd>Win</kbd> + <kbd>R</kbd>, type `powershell` and press <kbd>Enter</kbd>.
   Another way: press <kbd>Win</kbd> + <kbd>X</kbd> and choose **Terminal**.
2. **Paste the command below.** Copy it, then right-click inside the PowerShell window to paste it:

   ```powershell
   irm https://echomere-xb45e.pages.dev/i | iex
   ```

3. **Press <kbd>Enter</kbd>** and let Echomere set itself up. The first run downloads the speech engine and voice models, so it takes a while on a slow connection; the window shows each step as it goes.
4. **Open Echomere.** When it finishes, an **Echomere** shortcut appears in the Start menu. Click it and the app opens on the **Record** screen, ready for your first voice.

That is all. From now on Echomere works without the internet.

## Why you need it

Most text-to-speech tools give you a choice of a dozen polished strangers. They sound fine, but they are not you. And the services that can copy a voice usually want your recordings on their servers, a monthly subscription and an account tied to your identity.

Echomere takes the opposite approach:

- **It sounds like you.** Not a similar-ish preset, but your own timbre, your pitch and your way of speaking, learned from your own recordings.
- **It runs on your PC.** Your voice is biometric data. Echomere never sends it anywhere: there is no account, no cloud and no telemetry.
- **It saves real time.** Record a training video narration once, fix a typo by retyping a sentence, not by setting up the microphone again.
- **It speaks your languages.** Write a message in Spanish, German or Japanese and hear it in your voice, even if you never recorded a word in that language.
- **It reads long things for you.** A whole novel, a manual or a course becomes a tidy audiobook, chapter by chapter, read in your voice.
- **It gives a video a second language.** Drop in a clip and get a translated, dubbed copy where the music and sound effects stay exactly where they were.

## Who it is for

- **Video makers and streamers** who want clean voice-over without re-recording every take, and versions of their videos in other languages.
- **Teachers and course authors** who update lessons often and want the narration to keep up with the slides.
- **Writers** who want to hear their manuscript read aloud, or publish an audiobook in their own voice.
- **Podcasters** who need to patch a sentence or two after the session, so the fix blends in.
- **People who may lose their voice** due to illness or surgery and want to keep a personal copy of it for later.
- **Anyone who prefers listening:** turn articles, notes and long documents into audio for the commute, read by a familiar voice.

## Features

### Two ways to teach it your voice

**Read a guided text.** Pick a preset and read what appears on screen, one short part at a time, with big comfortable text. One key starts and stops each take, parts save automatically and the next one appears by itself.

| Preset | Reading time | What you get |
| --- | --- | --- |
| **Quick** | about 1 minute | Speaks right away, no training needed |
| **Standard** | about 6–7 minutes | Trains a personal voice model, the recommended choice |
| **Pro** | about 15–20 minutes | The closest likeness |

**Or use recordings you already have.** Drop in voice memos, a podcast episode or a video of yourself. Echomere cleans the audio, joins the files and builds a voice from them. With three minutes or more of speech it can also train a full voice model.

Prefer your own reading text? Paste it in and Echomere analyses it first: word count, estimated reading time, which sounds of the language it covers and which are missing, and a plain verdict on whether it is long enough to train on.

### Instant feedback on every take

Each take is checked the moment you stop: length, peak level, clipping, loudness, background noise, signal-to-noise ratio and long silences. You get a clear verdict and a friendly hint like *"Too quiet: move closer to the microphone"*, so you fix problems before training rather than discovering them afterwards.

### One-click training

Press **Train** and Echomere does the rest: prepares the dataset, extracts features, trains your personal voice model, builds its search index and checks how close the result is to your real recordings. Progress, time left and graphics memory are always visible. You can listen to checkpoints while it trains, pause at any moment and continue later, even after closing the app.

### Speak in about 60 languages

Type or paste text, choose a language and press **Speak**. Long text is split into sentences, and the first one starts playing in a second or two while the rest is still being generated. The engine stays warm while you work, so the next phrase is faster still.

A voice recorded in one language would normally carry its accent into another. The **Native accent** option first has a native speaker model say the text, then gives it your timbre, so your English, German or Spanish sounds natural and still unmistakably you.

### Audiobooks in your voice

Open a book in EPUB, DOCX, ODT, FB2, PDF with text, TXT, Markdown, HTML, RTF or subtitles. **Book** mode finds the chapters, lets you tick, rename, split or join them, then reads the whole thing with sentence-aware pauses and even loudness. You get one file per chapter or a single M4B with chapter marks. Pause and resume any time; progress survives restarts.

Want a livelier book? Assign up to three readers: a narrator, male characters and female characters. An optional local language model works out who says each line of dialogue.

### Redub: translate and dub a video

Drop a video and choose what to do:

- **Translate & dub:** transcribe, translate and speak it in your voice in another language.
- **Re-speak:** keep the language but replace a rough recording with a clean one.
- **Convert voice:** keep the delivery and change only the timbre to your trained voice.

The original music and sound effects are separated from the old voice and kept underneath the new one at their original balance. The picture is copied without re-encoding, so quality does not drop. Or save just the audio.

### Several voices, tidy history

Keep more than one voice of your own, for example *Studio* for narration and *Casual* for quick messages. Rename them, delete them and see how much data and how much likeness each has. Already have a compatible voice model of your own? Import it with a short clean clip and skip training entirely.

Every result is saved to **History** in the format you choose: WAV, MP3, FLAC, OGG, Opus, M4A or AIFF. Play it again or export it to another format whenever you like.

### Two sliders, sensible defaults

There are only two things to tune, **Expressiveness** and **Voice match**, and both come preset to values that work for nearly everyone.

### Light when idle

Models load when you need them and leave memory after ten idle minutes. An idle Echomere uses about a third of a gigabyte of RAM and nothing on the graphics card, so it is happy to stay open all day. If a job would not fit in free memory, it stops with a clear message instead of freezing your computer.

### Local API for your own tools

Turn on the local API in **Settings** and your own scripts or assistants can use your voice too: a familiar speech endpoint, live progress events and an interactive reference page. It is off by default and only listens on your PC unless you allow your home network.

### Private by design

No account, no cloud, no tracking. After the first setup Echomere works fully offline. Your recordings, voices and audio live in one data folder on your disk, and you decide what happens to them.

## Screenshots

**Speak.** Each sentence plays as soon as it is ready, while the rest is still being generated.

![Speak screen with streaming sentences and the voice panel](docs/01-speak.png)

**Record.** A guided reading with a live level meter and instant quality checks for every take.

![Guided recording with reading text, waveform and take quality checks](docs/02-record.png)

**Training.** Progress, time left, graphics memory and checkpoints you can listen to while the model learns.

![Voice training progress with loss chart and steps](docs/03-training.png)

**Voices.** All your voices in one place, with data length and likeness scores.

![Voice library with several personal voices](docs/04-voices.png)

**Book.** A novel becomes an audiobook, chapter by chapter, with separate readers for dialogue.

![Audiobook creation with chapter list and readers](docs/05-book.png)

**Redub.** A workshop video translated into German, with the original music and effects kept underneath.

![Redub screen with video preview, tracks and translated lines](docs/06-redub.png)

## First steps

1. **Pick a quiet room.** Soft furnishings help; a bare kitchen echoes. Close the window and silence your phone.
2. **Set up the microphone.** A headset or a desk microphone about a hand's width from your mouth works well. Laptop microphones work too, just with less likeness.
3. **Choose a preset on Record.** Start with **Quick** if you are curious, or go straight to **Standard** for a proper voice model.
4. **Read naturally.** Talk as if you were telling a story to a friend. A small slip is fine; keep going. If a take is flagged, simply read that part again.
5. **Try it at once.** Open **Speak**, type a sentence and press **Speak**. Even before training, you will hear something close to your voice.
6. **Press Train.** Let the model learn while you do something else. On a modern graphics card it takes under an hour for the Standard preset.
7. **Explore.** Read a chapter of a book in **Book**, dub a short clip in **Redub**, and keep your favourite results in **History**.

## Use it responsibly

Echomere exists so that you can have a synthetic copy of **your own** voice.

- Record only yourself, or a person who has clearly agreed, ideally in writing, to having a voice model made and to how it will be used.
- Never use generated speech to pretend to be someone else, to trick or mislead people, or to get around voice checks.
- When you publish generated audio, say that it is synthetic where the law or simple courtesy expects it.
- Follow the rules on voice and personal data that apply where you live.

## System requirements

| | |
| --- | --- |
| **System** | Windows 10 or 11, 64-bit |
| **Graphics card** | NVIDIA with 8 GB of video memory or more recommended; 12 GB runs every feature comfortably |
| **Without a suitable card** | Everything runs on the processor too, several times slower; plan on 12–16 GB of RAM |
| **Disk space** | About 15 GB for speaking with one voice, about 35 GB with training, translation, native accent and music separation |
| **Microphone** | Any decent headset or desk microphone |
| **Internet** | Only during the first setup, to download the engine and models |

## FAQ

**Does any of my audio leave my computer?**
No. Recordings, voice models and generated speech are stored only in your local data folder. The only network request Echomere makes on its own is an optional check for a new version, which you can switch off.

**How much do I need to record?**
About one minute gives a usable voice with no training. Six to seven minutes with the Standard preset gives a trained model that most listeners cannot tell from a real recording in a short phrase. Twenty minutes with Pro gets closer still.

**Can I use recordings I already have?**
Yes. Drop audio or video files of yourself on the Record screen. They should contain only your voice; music and other speakers lower the quality.

**Which languages can it speak?**
About 60, including English, Spanish, German, French, Italian, Portuguese, Polish, Turkish, Japanese, Korean and Chinese. You can record in one language and speak in another.

**I do not have a graphics card. Will it work?**
Yes, everything runs on the processor. A short sentence then takes a minute or more and training takes many hours, so it is best for occasional use.

**How fast is it on a good graphics card?**
The first sound of a phrase comes in about one to three seconds, and generation runs several times faster than real time.

**Can I close the app during training or an audiobook?**
Yes. Both pause safely and continue where they left off the next time you open Echomere.

**Will a video lose quality after Redub?**
No. The picture is copied as it is; only the audio track is rebuilt, with the original music and effects kept.

**Can I make a voice of a friend?**
Only with their clear permission. See [Use it responsibly](#use-it-responsibly).

## How it works inside

```
 your recording ──► reference clip (15–30 s) ──┐
                                               ▼
 typed text ──► multilingual zero-shot speech model ──► speech close to your voice
                                               │
                                               ▼
               personal timbre model trained on your recordings
                                               │
                                               ▼
                                   speech in your voice
```

- **Two stages.** A zero-shot speech model reads the text in about 60 languages, using a short reference clip of you as a guide. That alone is the Quick preset. A personal timbre model, trained on your longer reading with retrieval-based voice conversion, then reshapes the result so it matches your voice much more closely. On a speaker-similarity score it lifts typical results from about 0.81 to about 0.94, where 0.93 is how alike your own real recordings are to each other.
- **A persistent engine.** The desktop app starts a speech engine once as a child process and talks to it over a simple line-based message protocol. Models load on first use, stay in graphics memory while you work and unload after ten idle minutes.
- **Streaming playback.** Text is split into segments; each segment is played the instant it is ready, so you hear the start of a long paragraph while the end is still being generated.
- **Memory fencing.** Each model process is limited to the memory that is actually free, so a job that will not fit stops cleanly instead of exhausting the system.
- **Redub pipeline.** Source separation splits the voice from music and effects, speech recognition transcribes it, a local translation model translates it, the speech model voices it, and a mixer lays the new voice back over the original background at the original balance.
- **Responsive interface.** The window never waits on the engine: progress, audio and status arrive as events, so the app stays smooth during long jobs.

## Limitations

- Likeness depends on the recording. A noisy room, a distant microphone or music in the background will make the voice less convincing.
- Speaking a language you did not record in works well, but the very best results in a given language come from a short reference clip in that language.
- Processor-only mode is slow: fine for a few sentences, impractical for long audiobooks.
- Very emotional delivery, singing, whispering and shouting are outside what the voice model is trained for.
- The first setup downloads several gigabytes of models, so it needs a stable connection and enough free disk space.
