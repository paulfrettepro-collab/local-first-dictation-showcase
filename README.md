# Local-First Dictation

**System-wide voice dictation for macOS where the audio never leaves the machine. Local Whisper inference with GPU acceleration, a native overlay, and explicit switches for the rare cases where the cloud is worth it.**

Like the rest of this series, this is a descriptive showcase and the production code stays private. The tool has been in daily use since March 2026 as one brick of a larger [personal AI system](https://github.com/paulfrettepro-collab/personal-ai-system-showcase), and it exists for one reason: your voice is among the most personal data you produce, so where it gets processed should be a deliberate choice.

## What it does

- One hotkey starts recording anywhere in macOS; the same hotkey stops, transcribes, and pastes the text at the cursor. Unlimited duration, French and English detected automatically.
- A native Swift overlay gives silent feedback through four animated states: live waveform with a timer while recording, a progress sweep while transcribing, a checkmark with the word count on success, an explicit error state on failure. No sounds by default; the overlay is the interface.
- A separate meeting mode is built for speed and duration: it launches instantly, records long sessions locally with minimal on-screen presence, then produces a transcript, a structured summary (context, key points, decisions, actions), and a compressed audio archive.
- A user-maintained vocabulary file is injected into the decoder. The small curated list targets the two failure modes I actually hit in French: frenchified English terms and mangled proper nouns.

## Local by default, cloud by decision

The split is explicit and lives in configuration, not in fine print:

- **Dictation is 100 percent local.** Inference runs on-device (whisper.cpp with Metal GPU acceleration, large-v3-turbo class model). Nothing is uploaded, ever. In daily use it has fully replaced the built-in macOS dictation; French quality is the reason.
- **Meeting transcription can use a hosted model** when the accuracy and speed of the best cloud transcription models are worth it, with automatic fallback to the local engine when the API is unavailable. One switch locks transcription fully on-device.
- **The meeting summary is the honest caveat**: it currently runs on hosted models. For a sensitive meeting the summary is simply turned off; with transcription locked to local and the summary off, nothing of that meeting ever leaves the machine.

That is the whole philosophy: sovereignty as a switch you own, not a promise you trust. Its sibling, [Instant Assistant](https://github.com/paulfrettepro-collab/instant-assistant-showcase), deliberately makes the opposite trade for interactive speed; in this ecosystem the choice is made per use.

## The engineering that makes local feel instant

Local inference is only a real alternative if it does not feel like a downgrade. Two decisions carry most of the result:

- **The model server starts while you are still speaking.** Loading a 1.5 GB model cold was the dominant cost, so a persistent local inference server is spawned at recording start, and its warm-up happens during the recording itself. Measured stop-to-pasted-text latency dropped from a measured 3.1 seconds to about 1.5 seconds, with decoding parameters pinned so the server matches CLI quality exactly.
- **Voice activity detection guards against hallucination.** Whisper models invent text on silence; segmenting on real speech boundaries with a VAD model removes that entire failure class instead of patching its symptoms.

The unglamorous parts got the same care: the meeting mode survives hotkey mashing, key repeat, and process races through an atomic lock, stale-lock recovery, and a guard that verifies a process identity before ever killing it. Two recordings can transcribe in parallel without touching each other. This is the kind of correctness work a weekend script never gets and a daily tool cannot live without.

## What it is not

- Not an app store product; it is built for one user's machine and habits, installed by script.
- Not a universal transcription service: it is tuned for French and English.
- The local model is the quality ceiling for dictation; when a future local model beats it, swapping is a configuration change.

## About

Built and operated by **Paul Fretté**, AI adoption and data engineering consultant (Nantes, France), as part of a [self-improving personal AI system](https://github.com/paulfrettepro-collab/personal-ai-system-showcase). The system-level study of running large open-weight models fully at home lives in the [local LLM lab](https://github.com/paulfrettepro-collab/personal-ai-system-showcase/blob/main/docs/local-llm-lab.md).

- LinkedIn: [linkedin.com/in/paul-frette-20a74b110](https://www.linkedin.com/in/paul-frette-20a74b110)
- Live demo on request.

---

© 2026 Paul Fretté. All rights reserved. This repository is a descriptive showcase; no license is granted for reuse of its content. The production codebase is private.
