---
title: "Rustems"
excerpt: "Cross-platform desktop app for splitting audio into stems and transferring them to a Kano Stem Player."
header:
  teaser: /assets/images/rustems-teaser.png
---

Rustems is a cross-platform desktop application built with Rust and Tauri for
splitting any song into its individual stems - vocals, drums, bass, and melody
- and transferring them directly to a Kano Stem Player device over USB.

#### Audio Processing Pipeline

Stem splitting is handled by running inference against **htdemucs**, a source separation model, via ONNX Runtime - meaning the model
runs entirely locally with no external API calls. The audio pipeline handles
MP3, FLAC, WAV, and OGG inputs, with normalization and resampling applied
before inference to ensure consistent model input regardless of source format.

#### Reverse-Engineered USB Protocol

The Kano Stem Player has no official developer documentation. To enable direct
device communication, I reverse-engineered its USB protocol by observing the
data the official software sends during file transfers and reconstructing the
message format from that.

The resulting communication layer is thread-safe, handles chunked data
transfer, and tracks device state throughout - supporting file upload,
deletion, and storage queries as distinct async commands.

#### Why Rust and Tauri

Rust was a good fit for the low-level USB and audio processing work -
ownership semantics make the threading guarantees easier to enforce, and the
performance headroom matters when running local ML inference. Tauri provides
the desktop shell without the memory overhead of frameworks like Electron,
keeping the app lightweight for a tool that's already doing CPU/GPU-intensive
work in the background.

{% include figure popup=true image_path="/assets/images/rustems-screenshot.png" alt="Rustems app screenshot" caption="Rustems desktop UI" %}

---

*Source available on [GitHub](https://github.com/Kaybo-hub/Rustems).*