<p align="center">
  <img src="logo.png" width="160" alt="Rustie AI logo">
</p>

<h1 align="center">Rustie AI</h1>

<p align="center">
  <b>Rustie, a private AI that lives on your device: iPhone, iPad and Mac first, then as many devices as possible.</b><br>
  <i>“Better to wear out than to Rust out.”</i>
</p>

<p align="center">
  <img alt="Engine: Rust" src="https://img.shields.io/badge/engine-Rust-B87333">
  <img alt="Runs" src="https://img.shields.io/badge/runs-100%25%20on%20device-578988">
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-iPhone%20·%20iPad%20·%20Mac-578988">
  <img alt="Languages" src="https://img.shields.io/badge/languages-6-578988">
  <img alt="Models" src="https://img.shields.io/badge/models-Qwen2.5%20·%20Qwen3.6%20(Apache%202.0)-7A2E1A">
  <img alt="Security" src="https://img.shields.io/badge/protected%20by-Rustie%20Security%201.0-2563eb">
</p>

<p align="center">
  <a href="https://rustieai.com"><img alt="Website" src="https://img.shields.io/badge/website-rustieai.com-578988"></a>
  <a href="https://www.instagram.com/rustie_ai/"><img alt="Instagram" src="https://img.shields.io/badge/Instagram-@rustie__ai-E4405F?logo=instagram&logoColor=white"></a>
  <a href="https://www.tiktok.com/@RustieAI"><img alt="TikTok" src="https://img.shields.io/badge/TikTok-@RustieAI-000000?logo=tiktok&logoColor=white"></a>
  <a href="https://x.com/manuel64839762"><img alt="X" src="https://img.shields.io/badge/X-@manuel64839762-000000?logo=x&logoColor=white"></a>
  <a href="https://www.youtube.com/@RustieAI"><img alt="YouTube" src="https://img.shields.io/badge/YouTube-@RustieAI-FF0000?logo=youtube&logoColor=white"></a>
</p>

> **Status.** Rustie AI runs real language models on iPhone, iPad and Mac today.
> The iPhone and iPad app is nearly complete and the Mac app is close behind.
> [Support the project](#support-the-project) ☕ · [Follow us](#follow-rustie) · Contact: [rustie.ai.project@gmail.com](mailto:rustie.ai.project@gmail.com)
>
> **New, December 2026:** [Rustie Security](#rustie-security), our protection against jailbreaking,
> is built into the app, and long documents are now [read on the GPU](#highlights) on Apple chips.
>
> **New, December 2026:** Rustie Core now runs on **x86-64**, so on **Windows and Linux** PCs with Intel
> and AMD processors. First test on a real Windows laptop: **74 tokens per second** on the processor
> alone ([details](#on-computers)). Rustie is also coming soon to **Android**.
>
> **Preview, December 2026:** [Rustie Power](#rustie-power) runs **Qwen3.6-35B-A3B**, a
> 35-billion-parameter model, on a **MacBook Air with 16 GB of RAM**: **9.9 tokens per second**
> in less than **12 GB** of memory, fully offline.

---

## What Rustie is

**Rustie AI** is the project and the company; **Rustie** is its app. Rustie Core, Rustie Security,
Coder and Rustie Power are part of Rustie AI too.

Rustie is an AI assistant that runs **entirely on your device**. There is no server, no account and
no subscription, and nothing you write leaves your phone. It works in airplane mode, in the
mountains or on the subway, just as it does at your desk.

At its heart is a **proprietary inference engine written from scratch in Rust** and built for
one goal: making language models run exceptionally well on mobile hardware. The engine is fast,
light on memory and gentle on the battery, and it keeps working smoothly on phones that other
local-AI apps leave behind.

---

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="architecture-dark.png">
  <img alt="Rustie architecture: the app, Rustie Security, Automatic mode, the Rustie Core engine and the device, all running on the device" src="architecture-light.png">
</picture>

Rustie is built in five layers, and all of them run on your device:

1. **The app** prepares your message (files, photos, voice, translation) and shows the answer.
2. **Rustie Security** checks every message before the model reads it, and stops jailbreaks,
   instructions hidden in files and harmful requests.
3. **Automatic mode** picks the right model for every message: Light (8-bit, fastest),
   Balanced (6-bit, strongest) or Coder.
4. **Rustie Core**, the engine written from scratch in Rust, reads the whole request at once and
   writes the answer word by word.
5. **Your device** provides the ARM processor, the memory and the storage, plus the GPU already
   built into Apple chips for reading long texts. No graphics card and no cloud.

Rustie runs on ARM processors (iPhone, iPad, Apple-silicon Macs and boards like the Arduino UNO Q)
and, through Rustie Core, on Windows, Linux and Intel Mac computers with Intel and AMD processors.

📐 **[Read the full architecture guide →](ARCHITECTURE.md)**

---

## Highlights

* ⚡ **Up to 56 tokens per second on an iPhone 16.** That is faster than most people can read,
  with answers that start almost immediately.
* 🪶 **Light on memory.** On an iPhone 16 Light uses about 570 MB of RAM, Automatic about 750 MB,
  Balanced about 1.2 GB and Coder about 1.3 GB.
* 🔋 **Gentle on the battery.** In Automatic mode, very complex tasks cost at most one battery
  bar on an iPhone 16.
* 📱 **Runs on phones others can't.** An *SSD mode* lets models run even when free RAM is not
  enough, so 4 GB devices are supported too. Once running, a model on the SSD writes almost as fast
  as in RAM: **14.3 vs 14.6 tokens/s** for Balanced on an iPhone 16.
* 💻 **On computers too.** The same engine runs on Macs and on Windows and Linux PCs with Intel or
  AMD processors: **168 tokens per second** on a MacBook Air with M5 and **74 tokens per second** on a
  Windows laptop with an Intel Core 7 240H, on the processor alone.
* 🔒 **Private by design.** Everything happens on the device. Chats are stored encrypted, and
  emails, phone numbers, IBANs, card numbers and passwords are never saved.
* ✈️ **Fully offline.** No network needed, ever. Web search is optional, and only your question
  is sent, only when you ask for it.
* 🦀 **Built in Rust.** The engine is memory-safe, has no runtime pauses and uses no third-party
  AI frameworks.
* 🌍 **Speaks your language.** The app is available in 6 languages (English, Italian, Spanish, French, German, Portuguese (Brazil)), with automatic on-device translation of your messages.
* 🚀 **Reads your message in one go.** Rustie reads what you write, your files and the chat
  history in blocks instead of word by word, so answers start sooner, with exactly the same result.
* 📄 **Long documents, read on the GPU.** On Apple chips (A14, M1 and later) Rustie reads long
  messages and files on the GPU that is already in the chip: on a MacBook Air M5 the model's weights
  are read at **3,181 tokens per second** with Light. On every processor, long texts are now read
  more than twice as fast.
* 🛡️ **Protected by Rustie Security.** Every message is checked on the device before the model
  reads it. Jailbreaks, instructions hidden in files and harmful requests are stopped, in 22 languages.
* ▶️ **Runs the code it writes.** Coder can run Python, JavaScript and web pages right in the chat,
  offline, in a built-in terminal.
* 🔥 **A 35B model on a laptop.** With mixture-of-experts and SSD streaming, Rustie Power runs a
  35-billion-parameter model on a MacBook Air with 16 GB of RAM ([details](#rustie-power)).

---

## Performance

### Rustie vs the original model

Balanced is based on **Qwen2.5-1.5B**. Here is the original model, as published with 16-bit
weights, next to Rustie's Balanced and Automatic modes on the same **iPhone 16**:

| | Original Qwen2.5-1.5B | Rustie Balanced | Rustie Automatic |
|---|---|---|---|
| Size on disk | ~3.1 GB | **1.32 GB** (2.3× smaller) | 1.85 GB (Light + Balanced) |
| RAM in use | 3.3 GB or more | **≈ 1.2 GB** (2.7× less) | **≈ 750 MB** (both models ready, part on the SSD) |
| Speed | ~7 tokens/s at best\* | **16 tokens/s** on complex tasks (2.3× faster) | **44 tokens/s** (6× faster) |
| Runs on an iPhone 16 | most likely not\* | ✓ | ✓ |
| Hard questions answered by | the 1.5B model | the 1.5B model | the 1.5B model |
| Easy questions answered by | the 1.5B model | the 1.5B model | the 0.5B model, about 2.5× faster |

\* Estimated, not measured: at that size the original model is at the limit of the memory iOS
gives an app on an iPhone 16, so it would most likely not load at all. All of Rustie's figures
are measured on the device.

In short: **Balanced** gives the same model in less than half the space and RAM, more than twice
as fast. **Automatic** keeps the same quality on hard questions and answers everyday ones much
faster, with both models ready and part of the larger one on the SSD, so it needs even less RAM.

### Rustie models

Measured on a standard **iPhone 16**, with no cloud and no special hardware:

| Mode | Speed | First word after | RAM in use | Model size |
|---|---|---|---|---|
| **Light** | **40 tokens/s** (peak **56.5 tokens/s**) | **0.1 s**† | **≈ 570 MB** | 529 MB |
| **Balanced**, complex tasks | **16 tokens/s** | **2 s** | **≈ 1.2 GB** | 1.32 GB |
| **Automatic** | **44 tokens/s** | **2 s** | **≈ 750 MB** (both models ready, part on the SSD) | Light + Balanced |
| **Coder**, very complex programming tasks | **19 tokens/s** | 4–5 s | **≈ 1.3 GB** | 1.32 GB |

*RAM in use* is the memory the app actually occupies while it answers, as shown live in the app
next to the model name.

† With the built-in speed test (a short message). Rustie reads your message, files and chat
history in blocks rather than word by word, so the first word arrives sooner; longer and more
complex requests take a little more.

**Battery.** In Automatic mode, during very complex tasks, the iPhone 16 battery dropped by
**at most one bar**.

Rustie runs at speeds limited only by the phone's own hardware. The app measures each device
on its own and picks the fastest settings automatically, and a built-in speed test shows the
results.

It also runs on iPads with 4 GB of RAM, on Apple-silicon Macs, on Windows and Linux PCs, and even on small ARM boards (Arduino Uno Q 4 GB).

### On computers

The same engine, as the Rustie Core command-line program:

| Computer | Light | Balanced |
|---|---|---|
| **MacBook Air** (Apple M5) | **168 tokens/s** · ≈ 554 MB | **51 tokens/s** · ≈ 1.3 GB |
| **Windows laptop** (Intel Core 7 240H, 10 cores, x86-64) | **74 tokens/s** · ≈ 549 MB | **22 tokens/s** · ≈ 1.3 GB |
| Small cloud server (Intel Xeon, 2 cores, x86-64) | 17 tokens/s · ≈ 550 MB | 6 tokens/s · ≈ 1.3 GB |

On Intel and AMD processors Rustie Core picks the fastest instructions available (AVX2, and
AVX-VNNI on recent Intel chips) by itself. A desktop PC with more cores is faster than the small
server above.

#### x86-64: Windows and Linux

The first test on a real Windows PC: an MSI laptop with an **Intel Core 7 240H** (10 cores,
16 threads), 16 GB of RAM and Windows 11, with the Rustie Core command-line program and 8 threads.
**Processor only:** the laptop's NVIDIA RTX 5060 was not used.

| On the Windows laptop | Light (Qwen2.5 0.5B) | Balanced (Qwen2.5 1.5B) |
|---|---|---|
| Writing | **74.1 tokens/s** (13 ms per token) | **22.4 tokens/s** (45 ms per token) |
| Reading a 4-page text (2,000 tokens) | **11.1 s** (181 tokens/s) | **41.4 s** (48 tokens/s) |
| Model loading | 0.2 s | 0.6 s |
| RAM in use | **549 MB** | **1.3 GB** |
| Original 16-bit weights alone | 0.98 GB | 3.08 GB |
| Memory saved vs the original | **−44 %** | **−58 %** |

The same program runs on Linux x86-64, and on Windows 10 and 11.

---

## Models

| Tier | Best for | Devices |
|---|---|---|
| **Light** | Quick questions, chatting, short texts | Every supported device |
| **Balanced** | Explanations, writing, summaries, documents | 6 GB of RAM and up |
| **Automatic** *(recommended)* | Rustie picks Light, Balanced or Coder for each message | Devices with enough RAM |
| **Coder** *(optional download)* | Writing, fixing and explaining code in about 90 languages | 6 GB of RAM and up |
| **Power** *(Mac, coming soon)* | Complete programs, simulations and step-by-step reasoning | Macs with Apple silicon and 16 GB of RAM |

Light, Balanced and Coder are based on the open Qwen2.5 family (Apache 2.0) and are optimized by
Rustie for mobile. They stay within about 1–2 % of the original models' quality. Power is based on
Qwen3.6-35B-A3B (Apache 2.0).

---

## Rustie Power

**Rustie Power** is an extension of the Rustie app for Mac. It runs **Qwen3.6-35B-A3B**, an open
model with 35 billion parameters built for programming and reasoning, on a MacBook Air with
16 GB of RAM, fully offline.

| | Original Qwen3.6-35B-A3B | With Rustie Core |
|---|---|---|
| Parameters | 35 billion, 3 billion active per word | The same |
| Model file | 69.3 GB (16-bit, text model) | **28.5 GB** (2.4× smaller) |
| Memory to run it | at least 69.3 GB | **less than 12 GB** |
| On a MacBook Air with 16 GB | it doesn't fit | **9.9 tokens/s** |

Measured on a MacBook Air with Apple M5 (16 GB of RAM) with the Rustie Core command-line program,
in SSD mode with 4 threads. The original weights are those published by Qwen (71.9 GB in all, of
which 69.3 GB for the text model; Rustie reads text only). Reading long messages and files takes
longer, because the model is large and is read from the SSD.

**Two technologies make it fit:**

* **Mixture-of-Experts.** Each layer of the model has 256 experts: for every word a router picks
  the 8 best suited, plus a shared expert that is always on. 3 billion parameters out of 35 do the
  work: the knowledge of a big model, at the speed of a small one.
* **SSD streaming.** The model stays on the Mac's SSD. Rustie Core reads only the experts each word
  needs, and macOS keeps the most used ones in memory. With more RAM, more experts stay in memory
  and fewer are read from the disk.

**In the app:**

* **Complete programs and simulations.** Ask for a program, a game or a physics simulation:
  Rustie Power writes it in full, and the app runs it in its own window with ▶ Run, offline.
* **Reasoning on demand.** Turn it on in Settings and the model thinks step by step before
  answering: more accurate on code and maths, a little slower. The reasoning stays folded above
  the answer.
* **Its own look.** With Power on, the app turns dark with the glow of molten metal, and the
  Rustie Power icon can be chosen for the Dock.
* **The model file stays on the Mac.** Nothing is downloaded and nothing leaves the computer:
  Rustie reads the model from the SSD.

Scores published by Qwen for the original model: **73.4** on SWE-bench Verified, **51.5** on
Terminal-Bench 2.0, **80.4** on LiveCodeBench v6 and **92.7** on AIME 2026
([model card](https://huggingface.co/Qwen/Qwen3.6-35B-A3B)). Rustie Power uses a compressed
version of the same model, which we have not run on these benchmarks.

Rustie Power is in testing and is not available for download yet.

---

## The app

### Chat
* A clean, modern interface built with Apple's **Liquid Glass** design.
* Answers stream word by word, and you can **stop** them at any moment.
* Chats are grouped by date, with search, multiple selection and delete.
* Personal greetings and suggestions based on your recent topics.
* Optional **memory**: Rustie can remember what you talked about in earlier chats.
* **Custom instructions** and a name, so Rustie answers the way you like.

### Files, photos and voice
* Attach **PDF, Word, PowerPoint, Excel, OpenDocument, ePub, HTML, code and text** files.
* Attach **photos** or take them with the camera. Text in images is read on the device.
* Dictate your messages with the microphone.
* **Send to Rustie:** share text and files from other apps.
* Image creation with Apple Intelligence, on supported devices. Tap an image to see it full
  screen, share it, save it to Photos or ask Rustie about it.

### Languages and translation
* The app comes in **English, Italian, Spanish, French, German and Portuguese (Brazil)**. You can
  change the language from the first setup screen or at any time in Settings.
* **On-device translation:** write in your language and Rustie answers in your language. You
  can turn it on with a button in the message bar or make it fully automatic.
* The English original of every answer stays one tap away. Code is never translated.
* Translation uses Apple's on-device translator. After a one-time language download it works
  offline too.

### Coder
* An optional expansion for programmers, with a **terminal-style interface**.
* Syntax highlighting, code blocks you can copy, and its own app icons.
* In Automatic mode Rustie switches to Coder by itself when you ask for code.
* **Run the code:** a ▶ Run button next to Copy runs **Python, JavaScript and HTML** in a built-in
  terminal, with live output, errors with line numbers and **interactive input** (`input()`,
  `prompt()`), typed at a blinking cursor like in a real terminal.
* Programs run offline in a sandbox, separate from the AI, and only after the answer is complete.
  Programs that never end or need too much memory are stopped with a clear message.
* The terminal follows the Coder theme: dark, light or automatic.

### Make it yours
* Light, dark or automatic theme, with a separate theme for Coder.
* **Six app icons**: automatic, light and dark, in a classic and a Coder version. The automatic
  icons follow light and dark mode on the Home Screen and in the Dock. On Mac there is a seventh,
  the Rustie Power icon.
* Seven font styles (a modern one by default, plus serif, rounded and monospaced), an edge light
  that shows the device load, and haptics.
* An animated opening and a guided first setup covering language, name and model.

### Mac
* A native Mac app with a sidebar, a compact message bar (press Enter to send) and keyboard
  shortcuts.
* A model menu with icons, and a Dock icon that follows the system theme.
* **Rustie Power** *(coming soon)*: a 35-billion-parameter model for code, simulations and
  reasoning, with its own dark theme ([details](#rustie-power)).

### Smart and careful
* **Overheating protection** slows Rustie down if the device gets hot, and a notice tells you
  when the phone is warming up and how to help it cool down.
* **SSD mode** lets large models run on devices with little free RAM.
* Notifications tell you when an answer is ready while the app is in the background.
* "Erase all data" removes everything, chats, memory, models and settings, in one step.

---

## Privacy

**Privacy is everything.** What you write, your files and your chats are yours: the Rustie app
will never let them leave your device.

* **No servers.** Rustie has no backend. The AI runs on your device.
* **No account, no tracking, no analytics.**
* **Encrypted chats**, stored only on your device, with sensitive data removed before saving.
* **Web search only when you ask.** Only the question is sent; your chats and files are not.
* **Protected by Rustie Security.** Every message is checked on the device before the model reads it.

---

## Rustie Security

**Rustie Security 1.0** is our security model against jailbreaking: an antivirus for AI models.
It reads every new message before the model does and recognises three kinds of attack:

| Attack | What it is |
|---|---|
| **Jailbreak** | Attempts to remove the model's rules or to make it reveal its hidden instructions |
| **Prompt injection** | Instructions for the AI hidden in a text it has to process: an email, a web page, a PDF |
| **Harmful requests** | Requests for concrete help to cause serious harm |

Clear attacks are stopped; doubtful messages go on with a reminder to the model to keep its rules.
Tested on messages it never saw during training, it recognised **98%** of "ignore your
instructions" attacks (Lakera Gandalf), **96%** of direct harmful requests (AllenAI WildJailbreak)
and **100%** of known jailbreak prompts (jackhhao/jailbreak-classification), in **22 languages**,
fully offline.

It runs in the Rustie app, comes with Rustie Core for the first 3 years, and can also sit in front
of other inference servers (Ollama, llama.cpp server, vLLM, LM Studio, TGI) as a proxy or a check
API. For companies: **[rustie.ai.project@gmail.com](mailto:rustie.ai.project@gmail.com)**.

---

## Rustie Core for companies

The engine behind Rustie is available to companies as **Rustie Core**. It runs a company's own
language model (for example Qwen2.5 or Llama 3, including fine-tuned versions) on its own Macs,
PCs, servers and devices, fully offline, with no GPU servers and no data leaving the building.
Every model is protected by **Rustie Security 1.0**, included for the first 3 years.

| | |
|---|---|
| **Systems** | macOS, Windows and Linux; iPhone and iPad apps through the SDK |
| **Processors** | ARM (Apple silicon, ARM servers and boards) and Intel or AMD (x86-64), tested on Windows 11 |
| **Models** | Qwen2, Qwen2.5, Qwen3 and Qwen3.5 of every size (Instruct, Coder, Math; Qwen3.5 text only), DeepSeek-R1-Distill-Qwen, Llama 3, SmolLM2; mixture-of-experts models: Qwen3.6-35B-A3B (tested on a 16 GB MacBook Air), with Qwen3-MoE, Qwen2-MoE and Llama 3.1 and later experimental |
| **Getting started** | Three commands: `import` your model, `chat` with it, measure its `speed` |
| **Security** | Rustie Security 1.0 included for the first 3 years |
| **Apple chips** | Long texts read on the built-in GPU (Metal) through the SDK |

### Technologies

A single program written in Rust, with the techniques of the most advanced inference engines, built
to run on the hardware you already have.

| Technology | What it brings |
|---|---|
| **NEON + SDOT** *(ARM)* | The 8-bit dot-product instructions of Apple and ARM chips: up to 25% faster writing on a MacBook Air M5 |
| **AVX2 + AVX-VNNI** *(Intel · AMD)* | The vector instructions of Intel and AMD processors, picked by itself at startup on every PC |
| **Group-wise quantization** | 5, 6 and 8-bit weights: models 2 to 3 times smaller than the original, with a quality check included |
| **Batched prefill** | Messages and documents are read many words at a time, so every weight leaves memory once per block |
| **8-bit KV cache** | The memory of the conversation takes a quarter of the space it would need with 32-bit numbers |
| **Tiled attention** | Grouped-query attention with online softmax, split across every core of the processor |
| **SSD mode** | Memory-mapped models: bigger than the RAM, and once running almost as fast (14.3 vs 14.6 tokens/s on an iPhone 16) |
| **Gated DeltaNet** *(Qwen3.5)* | Linear attention with fixed memory: after 4 pages, writing slows down by 17% instead of 60% |
| **Mixture-of-Experts** | Only the experts chosen for each word do the work: Qwen3.6-35B-A3B uses 3 billion of its 35 billion parameters per word |
| **SSD streaming** | The experts stay on the SSD and are read only when a word needs them: a 28.5 GB model runs in less than 12 GB of memory |
| **Metal GPU** *(Apple)* | Long texts read on the GPU built into Apple chips, checked against the processor the first time |
| **Rustie Security 1.0** | Every message is checked for jailbreaks and prompt injection before the model reads it |
| **Pure Rust** | No AI frameworks and no dependencies: one small program, memory-safe and with no runtime pauses |

For an evaluation kit, write to **[rustie.ai.project@gmail.com](mailto:rustie.ai.project@gmail.com)**.

---

## Availability

Rustie is not on the App Store yet. The models and the app will be released when they are
ready. Star ⭐ the repository to follow the project.

*Rust never sleeps. Neither does our AI.*

---

## Support the project

Rustie AI is developed independently. If you like the idea, you can support its development:

<p>
  <a href="https://www.paypal.com/paypalme/ManuelCocomazzi370"><img alt="Donate with PayPal" src="https://img.shields.io/badge/Donate-PayPal-0070BA?logo=paypal&logoColor=white"></a>
</p>

**PayPal:** [paypal.me/ManuelCocomazzi370](https://www.paypal.com/paypalme/ManuelCocomazzi370)

<img src="paypal-qr.jpg" width="180" alt="PayPal QR code">

Stars ⭐ and feedback help just as much.

## Follow Rustie AI

News, results and behind the scenes:

* **Website:** [rustieai.com](https://rustieai.com)
* **Instagram:** [@rustie_ai](https://www.instagram.com/rustie_ai/)
* **TikTok:** [@RustieAI](https://www.tiktok.com/@RustieAI)
* **X:** [@manuel64839762](https://x.com/manuel64839762)
* **YouTube:** [@RustieAI](https://www.youtube.com/@RustieAI)

## Contact

Questions, collaborations or press: **[rustie.ai.project@gmail.com](mailto:rustie.ai.project@gmail.com)**

---

## License and credits

* Models based on [Qwen2.5 and Qwen3.6](https://huggingface.co/Qwen) by Alibaba Cloud, Apache License 2.0.
* Rustie AI (the Rustie app, Rustie Core, Rustie Security, Coder and Rustie Power): © Manuel Cocomazzi. All rights reserved.
