# AI Voice Enhancer

A practical workflow and toolkit for restoring poorly recorded dialogue using open-source AI models — turning camera-mic audio into something that sounds like it was captured with proper production sound gear.

## The Problem

Production audio doesn't always go to plan. Lavalier mics get left off, the boom op misses a take, or the only usable performance ends up on the camera scratch track. ADR can rescue the words, but rarely the energy of the on-set performance.

This project explores ways to keep the original on-set performance — its timing, intonation, and emotional delivery — while reconstructing the audio quality to something usable in a finished cut.

## Approaches Under Investigation

### 1. Reconstructive Speech Enhancement
Use AI models to denoise, dereverb, and rebuild lost frequency content directly from the camera-mic recording.

Candidate models:
- [ClearerVoice-Studio](https://github.com/modelscope/ClearerVoice-Studio) — MossFormer2 at 48 kHz, plus a speech super-resolution model
- [Resemble Enhance](https://github.com/resemble-ai/resemble-enhance) — two-stage denoiser + flow-matching enhancer at 44.1 kHz
- [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) — lightweight, real-time noise suppression
- [VoiceFixer](https://github.com/haoheliu/voicefixer) — general speech restoration (noise, reverb, low-res, clipping)

### 2. Speech-to-Speech Voice Conversion
Clone the actor's voice from clean ADR takes, then re-render the camera-mic audio through that voice. The on-set performance drives the timing and prosody; the cloned voice provides the studio-quality timbre.

Candidate stack:
- [RVC (Retrieval-based Voice Conversion)](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI)
- [w-okada/voice-changer](https://github.com/w-okada/voice-changer) as a UI front-end

### 3. Performance Transfer
Use the camera audio purely as a timing/intonation guide and warp the ADR onto it. This is what tools like Synchro Arts Revoice Pro (APT) do commercially; an open-source equivalent would combine forced alignment with pitch/time manipulation.

## Goals

- Document a reproducible local workflow on macOS (Apple Silicon) and Linux
- Compare model outputs on real production-degraded audio
- Provide scripts / notebooks for the most useful pipelines
- No subscriptions, no cloud accounts — local-only where possible

## Status

Early research stage. Roadmap and benchmarks coming next.

## License

MIT
