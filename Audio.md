<p align="center">
<img src="https://github.com/personamanagmentlayer/pcl-lite/raw/main/logo/logo.png" width="400" alt="PCL-Lite logo" /><br/>
<strong>PCL-Lite</strong><br/>
<em>The World's First Programming Language for AI Persona Management</em><br/>
Make AI behavior programmable, portable, and predictable.
</p>

---

# Audio

Bootstrap for **podcast, voiceover, sound design, transcripts**. 12 personas, 6 teams.

**Repo:** [bootstrap-audio/](https://github.com/personamanagmentlayer/pcl-lite/tree/main/bootstrap-audio) — [bootstrap_lite_audio_en.md](https://github.com/personamanagmentlayer/pcl-lite/blob/main/bootstrap-audio/bootstrap_lite_audio_en.md) · [bootstrap_lite_audio_fr.md](https://github.com/personamanagmentlayer/pcl-lite/blob/main/bootstrap-audio/bootstrap_lite_audio_fr.md)

---

## Quick commands

```bash
/persona +SCRIPT_AUDIO +A11Y_AUDIO
/persona audio duration=30m format=mp3 platform=podcast
/persona task "Outline a 30min podcast episode: intro, 3 segments, transcript strategy"
```

---

## Context

`/persona audio duration=… format=… platform=…` — Set once; personas use it for scripts/specs. Clear with `/persona audio clear`.

---

## Where to generate

**Multimodal AI:** If your chat can generate or read audio (e.g. ChatGPT "Read aloud", TTS), use the script in the same chat. **Otherwise** copy the script and paste into: ElevenLabs, Descript, Murf, Adobe Podcast, Audacity, CapCut. See [Guides](Guides) in the repo for links.

---

[Guides](Guides) · [Examples to Try](Examples-to-Try) · [Home](Home)
