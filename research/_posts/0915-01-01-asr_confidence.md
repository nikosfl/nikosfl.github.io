---
layout: post
title: Confidence Estimation for Automatic Speech Recognition
subtitle: knowing when a speech recognizer might be wrong
use-site-title: true
permalink: research/asr_confidence
involved: 2022-2025
---

Modern automatic speech recognition (ASR) systems can achieve impressive accuracy, yet they remain far from infallible. 
Background noise, overlapping speech, unfamiliar names, or heavy accents can still cause transcription errors. 
In real-world applications, however, knowing how much to trust a predicted transcription can be just as important as the transcription itself. 
That is the role of ASR confidence estimation: assigning a calibrated score—at the word, token, or utterance level—that reflects the likelihood that the recognizer got it right.

<p align="center">
  <img src="/img/confidence_asr.jpeg" width="600">  
</p>
<em><font size="-1">
Overview of word-level ASR confidence estimation and calibration. <br>
Diagram generated with Gemini (Nano Banana 3).
</font></em>

In practice, well-calibrated confidence scores allow downstream systems to make smarter decisions rather than blindly trusting every output. 
A voice assistant can decide whether to act directly on a command, ask the user for confirmation, or fall back to an alternative hypothesis. 
Similarly, in user-facing transcription products, confidence can help highlight uncertain words, filter out noisy segments, or prevent hallucinated text from degrading the experience.

During my time on the Siri ASR team at Apple, I worked on developing and maintaining ASR confidence models across a variety of underlying recognition architectures—--from more traditional pipelines to modern end-to-end systems. 
Because confidence estimation needs to generalize reliably across languages and speaking styles, a major part of this effort involved scaling and shipping solutions across all supported locales. 
Work in this area directly supported a range of user-facing Apple features, including Live Voicemail and other on-device transcription experiences.

<!-- last updated: 2026-12-17-->
