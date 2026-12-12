# Local-First Dictation

**I speak in French or English and the words appear at the cursor.** A compact Swift overlay shows when the Mac is listening, transcribing or ready. I can keep writing in the app I already have open.

## Cutting the wait after I stop speaking

The original version loaded the speech model after I finished talking. I moved that work into the recording period and kept the model in memory for the next dictation.

| Measured on the same Mac | Time from stopping to pasted text |
| --- | --- |
| Loading the model after recording | 3.1 seconds |
| Preparing the model while recording | About 1.5 seconds |

This comparison comes from the original macOS implementation using whisper.cpp and Metal. It describes the delay after recording on that setup. Longer recordings and other hardware can give different results.

## What stays local

The Mac transcribes ordinary dictation locally. A short vocabulary list helps with names and technical terms. Voice activity detection helps avoid transcribing silence.

Meeting summaries are a separate feature. A hosted summarizer receives the transcript when that option is enabled. The destination app also determines what happens to text once it has been pasted.

For a question and an answer in a floating window, I use [Instant Assistant](https://github.com/paulfrettepro-collab/instant-assistant-showcase).

[Personal AI System](https://github.com/paulfrettepro-collab/personal-ai-system-showcase) · [Request a demo](https://www.linkedin.com/in/paul-frette-20a74b110/)

© 2026 Paul Fretté. All rights reserved. This repository is a descriptive showcase. No license is granted for reuse of its content. The implementation is private.
