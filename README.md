# Multi-Agent Audio–Visual Content Generation

**Notebook-based prototype | Kuku FM project submission**

A modular pipeline for generating narrated audio–visual stories from a text prompt or script. The prototype connects language-model orchestration, emotion classification, speech synthesis, audio editing, transcription, and timed visuals.

![Original pipeline design](https://github.com/user-attachments/assets/cea709c7-cd75-4e41-86f7-a7ed76f2de21)

## Pipeline and implementation

| Stage | Notebook | Role |
| --- | --- | --- |
| Script drafting | [Multiagentic Script Writer](Codes/Multiagentic%20Script%20Writer.ipynb) | Six GPT-4-based agent roles using AutoGen |
| Script preparation | [Script Finaliser](Codes/Script%20Finaliser.ipynb) | Emotion markers and narration cues |
| Structure extraction | [Script Parser Report Generator](Codes/Script%20Parser%20Report%20Generator.ipynb) | Parse script sections and downstream metadata |
| Thumbnail generation | [Thumbnail Generator](Codes/Thumbnail%20Generator.ipynb) | Visual assets |
| Speech synthesis | [TTS](Codes/TTS.ipynb) | Narration and emotion-conditioned processing |
| Audio post-processing | [Audio Editor](Codes/Audio%20Editor.ipynb) | Timing, silence trimming, effects and overlays |
| Speech alignment | [Transcriber](Codes/Transcriber.ipynb) | Timestamped speech-to-text |
| Video assembly | [Synchronized Visuals](Codes/Synchronized%20Visuals.ipynb) | Align visual segments with audio timing |

The original design also describes voice cloning and style transfer; the completeness of those components has not been established from the public notebook inventory.

## Explore the prototype

Start with the script writer and finaliser, then follow the downstream notebooks. Review notebook-specific dependencies, model access requirements, inputs, and execution order before running them. A consolidated environment and tested end-to-end runner are not provided.

[Original output sample folder](https://drive.google.com/drive/folders/1pYmqrKBPigrozc9iqW0ZCftgiU7IyKNa) (access may be required).

## Scope

This is a research-engineering project submission, not a production integration at Kuku FM. The repository illustrates decomposition of a multimodal generation workflow; no measured production throughput, independent quality evaluation, or frame-accurate alignment guarantee is claimed.

Before reusing the pipeline, confirm rights to input media and consent for any voice synthesis involving a real person.
