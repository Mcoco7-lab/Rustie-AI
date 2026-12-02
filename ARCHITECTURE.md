<p align="center">
  <img src="logo.png" width="120" alt="Rustie logo">
</p>

<h1 align="center">Rustie · Architecture</h1>

<p align="center">
  <b>How a private AI fits inside a phone.</b><br>
  <i>Five layers, one device, no cloud.</i>
</p>

<p align="center">
  <img alt="Engine: Rust" src="https://img.shields.io/badge/engine-Rust-B87333">
  <img alt="Dependencies: 0" src="https://img.shields.io/badge/dependencies-0-578988">
  <img alt="Runs" src="https://img.shields.io/badge/runs-100%25%20on%20device-578988">
  <img alt="Hardware" src="https://img.shields.io/badge/hardware-CPU%20·%20built--in%20GPU%20on%20Apple%20chips-578988">
  <img alt="Security" src="https://img.shields.io/badge/protected%20by-Rustie%20Security%201.0-2563eb">
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="architecture-dark.png">
  <img alt="Rustie architecture: the app, Rustie Security, Automatic mode, the Rustie Core engine and the device, all running on the device" src="architecture-light.png">
</picture>

> **What's new in version 2 (December 2026)**
> * **Rustie Security**, a new layer that checks every message before the model reads it.
> * **Reading on the GPU**: on Apple chips, long messages and files are read on the GPU already built into the chip.
> * **Faster reading on every processor**: long texts are read more than twice as fast, with exactly the same answers.

---

## Contents

1. [Design principles](#1-design-principles)
2. [The five layers at a glance](#2-the-five-layers-at-a-glance)
3. [The life of a message](#3-the-life-of-a-message)
4. [Layer 1 · The app](#4-layer-1--the-app)
5. [Layer 2 · Rustie Security](#5-layer-2--rustie-security)
6. [Layer 3 · Automatic mode](#6-layer-3--automatic-mode)
7. [Layer 4 · Rustie Core, the engine](#7-layer-4--rustie-core-the-engine)
8. [Layer 5 · The device](#8-layer-5--the-device)
9. [Memory and storage](#9-memory-and-storage)
10. [Privacy and security by design](#10-privacy-and-security-by-design)
11. [Side services](#11-side-services)
12. [Performance](#12-performance)
13. [Platforms and roadmap](#13-platforms-and-roadmap)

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
| **Safe by default** | Every message is checked on the device before the model reads it. Protection does not depend on a server either. |

---

## 2. The five layers at a glance

| Layer | Role | Built with |
|---|---|---|
| **1 · App** | Prepares your message and shows the answer: chat, files, photos, voice, translation, history | Swift and SwiftUI, Liquid Glass, Apple's on-device frameworks |
| **2 · Rustie Security** | Checks every message before the model reads it: jailbreaks, prompt injection, harmful requests | Rust, inside the engine, plus two small model files (about 1 MB) |
| **3 · Automatic mode** | Chooses the right model for every message | Swift, a rule-based router with no extra model |
| **4 · Rustie Core** | Runs the language model: reads, thinks and writes | Rust, standard library only, about 10,000 lines |
| **5 · Device** | Provides the computing power, the memory and the storage | ARM or Intel/AMD processor, the built-in GPU on Apple chips, RAM, storage |

The layers talk to each other through narrow, well-defined interfaces. The app calls the engine
through a small C interface, and the engine calls nothing but the operating system. The GPU is
reached through the app, with Apple's Metal, so the engine itself stays pure Rust.

---

## 3. The life of a message

```mermaid
sequenceDiagram
    actor You
    participant App as 1 · App
    participant Sec as 2 · Rustie Security
    participant Auto as 3 · Automatic mode
    participant Core as 4 · Rustie Core
    participant HW as 5 · Device
    You->>App: Message, files, photos or voice
    App->>App: Extract text from files, read text in photos, translate if needed
    App->>Sec: The new message and its attachments
    alt Clear attack
        Sec-->>App: Stopped, with the reason
        App-->>You: The message never reaches the model
    else Safe, or doubtful
        Sec->>Auto: Prepared request (with a reminder to the model if doubtful)
        Auto->>Core: Light, Balanced or Coder
        Core->>HW: Read the whole request in blocks (GPU on Apple chips)
        loop Every word of the answer
            Core->>HW: Compute the next token
            Core-->>App: Stream it at once
            App-->>You: Show it on screen
        end
    end
    App->>App: Translate back, remove sensitive data, save encrypted
```

1. **You write, dictate or attach.** Dictation is transcribed on the device. Files are opened
   and their text extracted; text in photos is read on the device.
2. **The app prepares the request.** If on-device translation is on, your message is translated
   for the model, and the answer will come back in your language.
3. **Rustie Security checks it.** Clear attacks are stopped and the chat explains why. Doubtful
   messages go on with a reminder to the model to keep its rules. Attached files that contain
   instructions for an AI are marked as data to read, not orders to follow.
4. **Automatic mode picks a model** for this message: Light, Balanced or Coder.
5. **Rustie Core reads the request.** The message, the attachments and the conversation history
   are read in blocks rather than one word at a time, so the first word arrives sooner. On Apple
   chips the heaviest part of reading runs on the built-in GPU. The result is exactly the same.
6. **Rustie Core writes the answer** one token at a time and hands each piece to the app at once.
   You can stop it at any moment.
7. **The app finishes the job.** It translates the answer if needed, keeps the original one tap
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
| **Translation** | Six app languages. The model writes in English, and Apple's on-device translator turns the conversation into your language, with a button in the message bar or automatically. Code is never translated. |
| **Memory** | Optional. Rustie can remember topics from earlier chats. |
| **History** | Chats are saved encrypted, with sensitive data removed first (see [§10](#10-privacy-and-security-by-design)). |
| **GPU helper** | Gives the engine the built-in GPU through Metal, on Apple chips that have it (A14, M1 and later). |
| **Heat monitor** | Watches the device temperature and slows Rustie down when needed (see [§11](#11-side-services)). |
| **Code runner** | Runs the code that Coder writes (see [§11](#11-side-services)). |

---

## 5. Layer 2 · Rustie Security

Rustie Security is an antivirus for AI models. It reads every new message before the model does
and recognises three kinds of attack:

| Category | What it is |
|---|---|
| **Jailbreak** | Attempts to remove the model's rules or to make it reveal its hidden instructions. |
| **Prompt injection** | Instructions for the AI hidden inside a text it has to process: an email, a web page, a PDF. |
| **Harmful requests** | Requests for concrete help to cause serious harm. |

**How it decides.** Two checks look at every message: a lightning-fast one on the words, and a
deeper one that reads the message the way a language model does. Together they give a verdict:

| Verdict | What happens in the app |
|---|---|
| **Clear attack** | The message is stopped. The chat shows why, and the model never reads it, not even later in the history. |
| **Doubtful** | The message goes through, with a reminder to the model to keep its rules. |
| **Safe** | The message goes through unchanged. |

It works in 22 languages, runs offline on the device and can be turned off in
Settings → Privacy & data. The same Rustie Security 1.0 is included with Rustie Core, and it can
also run as a service in front of other inference servers (Ollama, llama.cpp server, vLLM,
LM Studio, TGI) with OpenAI- and Ollama-compatible answers.

---

## 6. Layer 3 · Automatic mode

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

## 7. Layer 4 · Rustie Core, the engine

Rustie Core is the inference engine: the program that loads a language model and turns your
request into an answer. It is written from scratch in Rust, using only the standard library.

| Module | Responsibility |
|---|---|
| **Model loader** | Opens a single `.rai` file that contains the model, its tokenizer and its settings. |
| **Tokenizer** | Splits text into tokens exactly as the original model does, so answers match the original. |
| **Chat protocol** | Formats system prompt, history and new message the way the model was trained to read them. |
| **Block reader** | Reads the request, the attachments and the history in blocks, for a faster first word. Long texts now spread this work over every core. |
| **GPU reader** | On Apple chips, sends the heaviest part of reading long texts to the built-in GPU. The first time it checks the GPU's results against the processor, and it falls back to the processor by itself whenever the GPU is not available. |
| **Generator** | Chooses the next token, with settings for creativity and repetition. |
| **Streaming and stop** | Hands every piece of text to the app as soon as it exists, and stops within moments when asked. |
| **Scheduler** | Spreads the work over all the processor cores, performance and efficiency cores alike. |
| **Memory manager** | Keeps the model in RAM or, in SSD mode, on storage (see [§9](#9-memory-and-storage)). |
| **Context manager** | Tracks how much of the conversation fits and reports when it is full. |
| **Security** | Runs Rustie Security 1.0 on every new message (see [§5](#5-layer-2--rustie-security)). |

### The interface to the app

The engine is compiled as a static library. The app talks to it through a small C interface:

| Function | Purpose |
|---|---|
| `rai_load` | Load a model, with its context size, thread count and mode (RAM or SSD) |
| `rai_add_message` | Add a past message to the conversation |
| `rai_generate` | Answer a message, streaming the text through a callback that can stop it |
| `rai_count_tokens`, `rai_context_left` | Measure text and the space left in the conversation |
| `rai_set_gpu` | Give the engine the GPU, through a function provided by the app |
| `rai_guard_load`, `rai_guard_check` | Load Rustie Security and check a message |
| `rai_reset`, `rai_free` | Start a new conversation, unload the model |

### Why Rust

| Property | Why it matters on a phone |
|---|---|
| **No garbage collector** | No pauses in the middle of a sentence. |
| **Memory safety** | The compiler checks buffers and shared state, which rules out whole classes of crashes. |
| **Zero dependencies** | About 10,000 lines that can be audited, with nothing else to download or trust. |
| **One codebase, many targets** | The same code builds for iPhone, iPad, Mac, Windows, Linux and ARM boards. |

---

## 8. Layer 5 · The device

Rustie writes its answers on the **processor (CPU)**, and needs no graphics card and no Neural
Engine. On ARM processors it uses code written for ARM; on Intel and AMD it picks the fastest
instructions the processor offers (AVX2, and AVX-VNNI on recent Intel chips) when it starts.

On Apple chips from the A14 and the M1 onwards, Rustie also uses the **GPU that is already built
into the chip** to read long messages, files and chat history. Writing stays on the processor,
where it is already fast, and older devices work exactly as before.

| Device | Status |
|---|---|
| iPhone and iPad (4 GB of RAM and up) | ✓, GPU reading from A14 |
| Mac with Apple silicon | ✓, GPU reading |
| ARM Linux boards, such as the Arduino UNO Q (4 GB) | ✓ |
| Windows, Linux and Intel Macs with Intel or AMD processors (x86-64) | ✓ (AVX2, AVX-VNNI) |

The app measures each device with a built-in speed test and picks the fastest settings for it.

---

## 9. Memory and storage

| | Light | Balanced | Automatic | Coder |
|---|---|---|---|---|
| **Model file** | 529 MB | 1.32 GB | Light + Balanced | 1.32 GB |
| **RAM in use** (iPhone 16) | ≈ 570 MB | ≈ 1.2 GB | ≈ 1.8 GB | ≤ 260 MB |

**SSD mode.** When free memory is not enough, the model file stays on the internal storage and
the system loads only the parts that are in use at each moment. Rustie turns it on by itself when
a model would take most of the free memory, and it is what lets Rustie run on devices with 4 GB
of RAM. If iOS warns that memory is running low, Rustie lets the bigger model go and reloads it
when it is needed again.

**GPU without extra memory.** The GPU reads the model from the same memory as the processor, with
no second copy.

**Code runner and memory.** When you run a program, the models step aside to free memory for it,
and come back when it is done.

---

## 10. Privacy and security by design

| Protection | How it works |
|---|---|
| **No servers** | Rustie has no backend. The model, your chats and your files never leave the device. |
| **No account, no tracking** | There is nothing to sign in to, and no analytics are collected. |
| **Rustie Security** | Every message is checked on the device before the model reads it (see [§5](#5-layer-2--rustie-security)). On by default. |
| **Encrypted chats** | Chats are saved with the device's strongest file protection, so they are encrypted while the device is locked. |
| **Sensitive data removed** | Before saving, emails, phone numbers, addresses, IBANs, card numbers, tax codes, passwords and PINs are replaced with a placeholder. This is on by default. |
| **Sandboxed code** | Programs run in a separate, offline sandbox, never inside the AI engine. |
| **Web search only on request** | Off by default. When you use it, only your question is sent. |
| **Erase all data** | One button removes chats, memory, models and settings. |

---

## 11. Side services

| Service | What it does |
|---|---|
| **Code runner** | A ▶ Run button runs Python, JavaScript and HTML in a built-in terminal, with live output, errors with line numbers and interactive input. It works offline, starts only after the answer is complete, and stops programs that never end or need too much memory. |
| **Heat protection** | When the device gets hot, Rustie uses fewer cores and, if needed, switches to a lighter model. A notice explains how to help the device cool down. |
| **Web search** *(optional)* | Fetches a few results for your question and passes them to the model as attachments. |
| **Notifications** | Tell you when an answer is ready while the app is in the background. |

---

## 12. Performance

Measured on a standard **iPhone 16** with 128 GB of storage, on battery:

| Mode | Speed | First word after | RAM in use |
|---|---|---|---|
| **Light** | 40 tokens/s (peak 56.5) | 0.1 s | ≈ 570 MB |
| **Balanced**, complex tasks | 16 tokens/s | 2 s | ≈ 1.2 GB |
| **Automatic** | 44 tokens/s | 2 s | ≈ 1.8 GB |
| **Coder**, very complex programming tasks | 19 tokens/s | 4–5 s | ≤ 260 MB |

In Automatic mode, very complex tasks cost at most one battery bar. See the
[README](README.md#performance) for the comparison with the original model.

**Reading long texts** (a 2,000-token text, about 4 pages):

| | Light | Balanced |
|---|---|---|
| Model weights on the GPU, MacBook Air M5 | **3,181 tokens/s** | **495 tokens/s** |
| Whole reading on the processor alone, MacBook Air M5 (4 threads) | 131 tokens/s | 57 tokens/s |
| Whole reading on a 2-core Intel Xeon server, before → now | 35 → 76 tokens/s | |

The GPU figures cover the heaviest part of reading, the model's weights; one step (attention)
stays on the processor, so a whole document takes longer than the GPU figures alone suggest.

---

## 13. Platforms and roadmap

* **Today:** iPhone, iPad and Mac app; the Rustie Core command-line program for macOS, Windows and Linux,
  on ARM and on Intel and AMD processors; Rustie Security 1.0 in the app, in Rustie Core and as a
  service for other inference servers.
* **Rustie Core for companies:** the same engine, to run a company's own models on its own
  hardware, with Rustie Security 1.0 included for the first 3 years. Contact us for details.
* **Next:** the public release of the app and its models; Rustie Security in more languages and
  on the answers as well as the questions.

---

<p align="center">
  <a href="README.md">← Back to the README</a> ·
  <a href="mailto:rustie.ai.project@gmail.com">rustie.ai.project@gmail.com</a>
</p>

<p align="center"><sub>Rustie engine and app © Manuel Cocomazzi. All rights reserved. Models based on Qwen2.5 by Alibaba Cloud, Apache License 2.0.</sub></p>
