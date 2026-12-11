---
name: free-ai-audio-generation
description: Help users generate speech, music, or sound effects without paid API calls by selecting local open-weight audio models and checking licenses, consent, and output quality. Use for text-to-speech, music generation, and sound-effect requests.
---

# Free AI audio generation

Prefer local inference when the user asks for a free option. Free hosted quotas can change; never promise unlimited use or silently call a paid API.

## Select a tool

- **Kokoro** ([official repository](https://github.com/hexgrad/kokoro)): a lightweight text-to-speech option. Check supported languages, voices, and voice/model terms for the chosen release.
- **F5-TTS** ([official repository](https://github.com/SWivid/F5-TTS)): a text-to-speech option for expressive speech. Verify the checkpoint's model card and terms separately from the code license.
- **AudioCraft / MusicGen** ([official repository](https://github.com/facebookresearch/audiocraft)): an option for text- or melody-conditioned music generation. Check the specific model's terms, especially commercial-use restrictions.

Treat software, model weights, voice assets, datasets, and generated output as separate licensing questions. Do not claim commercial rights based only on a repository's code license.

## Workflow

1. Identify whether the user needs speech, music, or a sound effect. Ask for language, duration, mood, format, and whether local execution is required when those details affect the result.
2. Choose the smallest suitable local model and check hardware, disk, and runtime requirements. For speech, confirm language and voice availability before recommending installation.
3. For speech, prepare clean text with punctuation and pronunciation notes. Generate a short sample, review pronunciation and pacing, then render the complete text.
4. For music or effects, specify genre or sound source, mood, tempo, duration, and intended use. Generate short candidates and review for clipping, artifacts, and unwanted vocals before keeping a result.
5. Give setup steps from the project's official documentation. State that local generation avoids API charges but still uses local compute and storage.

## Voice consent and safety

Do not clone or imitate a real person's voice without their explicit permission. Do not help create deceptive impersonations, fraudulent calls, or audio presented as an authentic recording of someone who did not make it. For permitted voice work, label synthetic audio where appropriate and keep evidence of consent.

## Nemotron and other language models

A language model such as Nemotron can draft scripts, prompts, and metadata, but a dedicated speech, music, or sound-generation model must produce the audio. Do not describe the language model itself as an audio generator.
