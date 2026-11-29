<p align="center">
  <img src="logo.png" width="120" alt="Rustie logo">
</p>

<h1 align="center">Rustie · Architecture</h1>

<p align="center">
  <b>How a private AI fits inside a phone.</b><br>
  <i>Four layers, one device, no cloud.</i>
</p>

<p align="center">
  <img alt="Engine: Rust" src="https://img.shields.io/badge/engine-Rust-B87333">
  <img alt="Dependencies: 0" src="https://img.shields.io/badge/dependencies-0-578988">
  <img alt="Runs" src="https://img.shields.io/badge/runs-100%25%20on%20device-578988">
  <img alt="CPU" src="https://img.shields.io/badge/hardware-ARM%20CPU%20·%20no%20GPU-578988">
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="architecture-dark.png">
  <img alt="Rustie architecture: the app, Automatic mode, the Rustie Core engine and the device, all running on the device" src="architecture-light.png">
</picture>

---

## Contents

1. [Design principles](#1-design-principles)
2. [The four layers at a glance](#2-the-four-layers-at-a-glance)
3. [The life of a message](#3-the-life-of-a-message)
4. [Layer 1 · The app](#4-layer-1--the-app)
5. [Layer 2 · Automatic mode](#5-layer-2--automatic-mode)
6. [Layer 3 · Rustie Core, the engine](#6-layer-3--rustie-core-the-engine)
7. [Layer 4 · The device](#7-layer-4--the-device)
8. [Memory and storage](#8-memory-and-storage)
9. [Privacy and security by design](#9-privacy-and-security-by-design)
10. [Side services](#10-side-services)
11. [Performance](#11-performance)
12. [Platforms and roadmap](#12-platforms-and-roadmap)

---

## 1. Design principles

| Principle | What it means in practice |
|---|---|
| **On the device, always** | Every step, from reading your message to writing the answer, happens on the device. There is no backend to call, and no account to create. |
| **Built for phones first** | On a phone the limits are memory, battery and heat, not raw computing power. Every layer is designed around those three limits. |
| **No borrowed AI stack** | The engine is Rustie's own, written from scratch in Rust. It does not use llama.cpp, Core ML or any other AI framework. |
| **Fast to the first word** | People judge speed by how quickly an answer starts. Rustie reads the whole request at once and streams the answer word by word. |
| **Predictable and safe** | Rust gives memory safety and no garbage-collection pauses, so an answer never stalls in the middle of a sentence. |
| **Private by construction** | Privacy is a property of the architecture, not a setting: there is simply nowhere for your data to go. |

---

## 2. The four layers at a glance

| Layer | Role | Built with |
|---|---|---|
| **1 · App** | Prepares your message and shows the answer: chat, files, photos, voice, translation, history | Swift and SwiftUI, Liquid Glass, Apple's on-device frameworks |
| **2 · Automatic mode** | Chooses the right model for every message | Swift, a rule-based router with no extra model |
| **3 · Rustie Core** | Runs the language model: reads, thinks and writes | Rust, standard library only, about 7,000 lines |
| **4 · Device** | Provides the computing power, the memory and the storage | ARM or Intel/AMD processor (CPU only), RAM, storage |

The layers talk to each other through narrow, well-defined interfaces. The app calls the engine
through a small C interface, and the engine calls nothing but the operating system.

---

## 3. The life of a message

```mermaid
sequenceDiagram
    actor You
    participant App as 1 · App
    participant Auto as 2 · Automatic mode
    participant Core as 3 · Rustie Core
    participant HW as 4 · Device
    You->>App: Message, files, photos or voice
    App->>App: Extract text from files, read text in photos, translate if needed
    App->>Auto: Prepared request
    Auto->>Core: Light, Balanced or Coder
    Core->>HW: Read the whole request in blocks
    loop Every word of the answer
        Core->>HW: Compute the next token
        Core-->>App: Stream it at once
        App-->>You: Show it on screen
    end
    App->>App: Translate back, remove sensitive data, save encrypted
```

1. **You write, dictate or attach.** Dictation is transcribed on the device. Files are opened
   and their text extracted; text in photos is read on the device.
2. **The app prepares the request.** If on-device translation is on, your message is translated
   for the model, and the answer will come back in your language.
3. **Automatic mode picks a model** for this message: Light, Balanced or Coder.
4. **Rustie Core reads the request.** The message, the attachments and the conversation history
   are read in blocks rather than one word at a time, so the first word arrives sooner. The
   result is exactly the same.
5. **Rustie Core writes the answer** one token at a time and hands each piece to the app at once.
   You can stop it at any moment.
6. **The app finishes the job.** It translates the answer if needed, keeps the original one tap
   away, removes sensitive data and saves the chat encrypted.

---

## 4. Layer 1 · The app

A native app for iPhone, iPad and Mac, built with SwiftUI and Apple's Liquid Glass design.

| Module | What it does |
|---|---|
| **Chat** | Streaming answers, stop button, chats grouped by date, search and multiple selection. |
| **Attachments** | Opens PDF, Word, PowerPoint, Excel, OpenDocument, ePub, HTML, code and text files, all on the device. |
| **Photos** | Reads text in images with Apple's on-device text recognition. |
| **Voice** | Dictation with on-device speech recognition, where the device supports it. |
| **Translation** | Six app languages. The model writes in English, and Apple's on-device translator turns the conversation into your language. Code is never translated. |
| **Memory** | Optional. Rustie can remember topics from earlier chats. |
| **History** | Chats are saved encrypted, with sensitive data removed first (see [§9](#9-privacy-and-security-by-design)). |
| **Heat monitor** | Watches the device temperature and slows Rustie down when needed (see [§10](#10-side-services)). |
| **Code runner** | Runs the code that Coder writes (see [§10](#10-side-services)). |

---

## 5. Layer 2 · Automatic mode

Automatic mode gives every message the model it needs. Easy questions get the fastest model,
hard ones get the strongest, and code goes to Coder.

| Model | Based on | Precision | Best for |
|---|---|---|---|
| **Light** | Qwen2.5-0.5B-Instruct | 8-bit | Quick questions, chatting, short texts. The fastest. |
| **Balanced** | Qwen2.5-1.5B-Instruct | 6-bit | Explanations, writing, summaries and documents. The strongest. |
| **Coder** *(optional)* | Qwen2.5-Coder-1.5B-Instruct | 6-bit | Writing, fixing and explaining code in about 90 languages. |

**How it decides.** A small set of rules looks at each message: whether it has attachments, how
long it is, what kind of request it is (explain, compare, write, solve, translate and so on, in
six languages), whether it contains maths and whether it asks for code. The rules run in
microseconds and need no extra model, so the choice itself costs nothing.

**Why switching is instant.** In Automatic mode both models stay loaded and ready. Each one keeps
its own copy of the conversation and only catches up on the messages it has not seen yet, so a
model never re-reads the whole chat when it takes over.

---

## 6. Layer 3 · Rustie Core, the engine

Rustie Core is the inference engine: the program that loads a language model and turns your
request into an answer. It is written from scratch in Rust, using only the standard library.

| Module | Responsibility |
|---|---|
| **Model loader** | Opens a single `.rai` file that contains the model, its tokenizer and its settings. |
| **Tokenizer** | Splits text into tokens exactly as the original model does, so answers match the original. |
| **Chat protocol** | Formats system prompt, history and new message the way the model was trained to read them. |
| **Block reader** | Reads the request, the attachments and the history in blocks, for a faster first word. |
| **Generator** | Chooses the next token, with settings for creativity and repetition. |
| **Streaming and stop** | Hands every piece of text to the app as soon as it exists, and stops within moments when asked. |
| **Scheduler** | Spreads the work over all the processor cores, performance and efficiency cores alike. |
| **Memory manager** | Keeps the model in RAM or, in SSD mode, on storage (see [§8](#8-memory-and-storage)). |
| **Context manager** | Tracks how much of the conversation fits and reports when it is full. |

### The interface to the app

The engine is compiled as a static library. The app talks to it through a small C interface:

| Function | Purpose |
|---|---|
| `rai_load` | Load a model, with its context size, thread count and mode (RAM or SSD) |
| `rai_add_message` | Add a past message to the conversation |
| `rai_generate` | Answer a message, streaming the text through a callback that can stop it |
| `rai_count_tokens`, `rai_context_left` | Measure text and the space left in the conversation |
| `rai_reset`, `rai_free` | Start a new conversation, unload the model |

### Why Rust

| Property | Why it matters on a phone |
|---|---|
| **No garbage collector** | No pauses in the middle of a sentence. |
| **Memory safety** | The compiler checks buffers and shared state, which rules out whole classes of crashes. |
| **Zero dependencies** | About 7,000 lines that can be audited, with nothing else to download or trust. |
| **One codebase, many targets** | The same code builds for iPhone, iPad, Mac and ARM Linux. |

---

## 7. Layer 4 · The device

Rustie runs on the **processor (CPU)**. It needs no graphics card and no Neural Engine, which
makes its behaviour the same on every device and leaves the GPU free for the interface. On ARM
processors it uses code written for ARM; on Intel and AMD it picks the fastest instructions the
processor offers (AVX2, and AVX-VNNI on recent Intel chips) when it starts.

| Device | Status |
|---|---|
| iPhone and iPad (4 GB of RAM and up) | ✓ |
| Mac with Apple silicon | ✓ |
| ARM Linux boards, such as the Arduino UNO Q (4 GB) | ✓ |
| Windows, Linux and Intel Macs with Intel or AMD processors (x86-64) | ✓ (AVX2, AVX-VNNI) |

The app measures each device with a built-in speed test and picks the fastest settings for it.

---

## 8. Memory and storage

| | Light | Balanced | Automatic | Coder |
|---|---|---|---|---|
| **Model file** | 529 MB | 1.32 GB | Light + Balanced | 1.32 GB |
| **RAM in use** (iPhone 16) | ≈ 570 MB | ≈ 1.2 GB | ≈ 1.8 GB | ≤ 260 MB |

**SSD mode.** When free memory is not enough, the model file stays on the internal storage and
the system loads only the parts that are in use at each moment. Rustie turns it on by itself when
a model would take most of the free memory, and it is what lets Rustie run on devices with 4 GB
of RAM.

**Code runner and memory.** When you run a program, the models step aside to free memory for it,
and come back when it is done.

---

## 9. Privacy and security by design

| Protection | How it works |
|---|---|
| **No servers** | Rustie has no backend. The model, your chats and your files never leave the device. |
| **No account, no tracking** | There is nothing to sign in to, and no analytics are collected. |
| **Encrypted chats** | Chats are saved with the device's strongest file protection, so they are encrypted while the device is locked. |
| **Sensitive data removed** | Before saving, emails, phone numbers, addresses, IBANs, card numbers, tax codes, passwords and PINs are replaced with a placeholder. This is on by default. |
| **Sandboxed code** | Programs run in a separate, offline sandbox, never inside the AI engine. |
| **Web search only on request** | Off by default. When you use it, only your question is sent. |
| **Erase all data** | One button removes chats, memory, models and settings. |

---

## 10. Side services

| Service | What it does |
|---|---|
| **Code runner** | A ▶ Run button runs Python, JavaScript and HTML in a built-in terminal, with live output, errors with line numbers and interactive input. It works offline, starts only after the answer is complete, and stops programs that never end or need too much memory. |
| **Heat protection** | When the device gets hot, Rustie uses fewer cores and, if needed, switches to a lighter model. A notice explains how to help the device cool down. |
| **Web search** *(optional)* | Fetches a few results for your question and passes them to the model as attachments. |
| **Notifications** | Tell you when an answer is ready while the app is in the background. |

---

## 11. Performance

Measured on a standard **iPhone 16** with 128 GB of storage, on battery:

| Mode | Speed | First word after | RAM in use |
|---|---|---|---|
| **Light** | 40 tokens/s (peak 56.5) | 0.1 s | ≈ 570 MB |
| **Balanced**, complex tasks | 16 tokens/s | 2 s | ≈ 1.2 GB |
| **Automatic** | 44 tokens/s | 2 s | ≈ 1.8 GB |
| **Coder**, very complex programming tasks | 19 tokens/s | 4–5 s | ≤ 260 MB |

In Automatic mode, very complex tasks cost at most one battery bar. See the
[README](README.md#performance) for the comparison with the original model.

---

## 12. Platforms and roadmap

* **Today:** iPhone, iPad and Mac app; the Rustie Core command-line program for macOS, Windows and Linux,
  on ARM and on Intel and AMD processors.
* **Rustie Core for companies:** the same engine, to run a company's own models on its own
  hardware. Contact us for details.
* **Next:** the public release of the app and its models.

---

<p align="center">
  <a href="README.md">← Back to the README</a> ·
  <a href="mailto:rustie.ai.project@gmail.com">rustie.ai.project@gmail.com</a>
</p>

<p align="center"><sub>Rustie engine and app © Manuel Cocomazzi. All rights reserved. Models based on Qwen2.5 by Alibaba Cloud, Apache License 2.0.</sub></p>
