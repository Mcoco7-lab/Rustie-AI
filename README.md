<p align="center">
  <img src="logo.png" width="160" alt="Rustie logo">
</p>

<h1 align="center">Rustie</h1>

<p align="center">
  <b>A dependency-free LLM inference engine in Rust, built for phones.</b><br>
  <i>“Better to wear out than to Rust out.”</i>
</p>

<p align="center">
  <img alt="Language: Rust" src="https://img.shields.io/badge/language-Rust-B87333">
  <img alt="Dependencies: 0" src="https://img.shields.io/badge/dependencies-0-578988">
  <img alt="Targets" src="https://img.shields.io/badge/targets-iOS%20·%20iPadOS%20·%20macOS%20·%20ARM64%20Linux-578988">
  <img alt="Models" src="https://img.shields.io/badge/models-Qwen2.5%20(Apache%202.0)-7A2E1A">
</p>

> **Status.** The engine works and runs real models on iPhone, iPad, Mac and ARM Linux today.
> The iPhone and iPad app is in active development and nearly complete; the Mac app follows.
> [Support the project](#support-the-project) ☕ · Contact: [rustie.ai.project@gmail.com](mailto:rustie.ai.project@gmail.com)

---

## Highlights

* **Written from scratch in Rust, with zero dependencies.** No llama.cpp, no Core ML, no Python at
  runtime. It is about 6,700 lines, compiled with full link-time optimization.
* **Up to 56 tokens/s on an iPhone 16**, with a 0.5 B-parameter model at 8-bit precision. The 1.5 B
  model runs at 18 tokens/s.
* **Memory-bandwidth-optimal.** Both models reach the same effective bandwidth on the phone (about
  23.5 GB/s, [§10](#10-measured-results)): the engine is limited by the hardware, not by its own
  overhead.
* **RAM is not a hard limit.** When RAM is not enough, the model runs straight from the internal
  SSD: weights stay on flash storage and the OS streams in only the pages being used. The resident
  memory of the 1.5 B model drops from 1.28 GB to 222 MB.
* **5-, 6- and 8-bit quantization** with clipping search. Quality stays within about 1–2 % of the
  original model, while the file shrinks by up to 2.3×.
* **Hand-written ARM NEON integer kernels** that compute directly on packed weights. They are
  7.5× faster than the scalar path on one core.
* **An adaptive thread pool** for big.LITTLE chips. The app measures the best thread count on
  each device.
* **An 8-bit KV cache** that uses a quarter of the memory of the usual 32-bit cache, with no
  measurable loss.
* **A complete LLM stack:** a tokenizer identical to Hugging Face's, a chat protocol, a sampler
  aware of code blocks, a language guard, streaming, and a conversion and evaluation toolkit.
* **Runs from phones down to a four-core Cortex-A53 board** with 310 MB of RAM.

---

## Abstract

Rustie is a large-language-model inference engine written from scratch in Rust, using only the
standard library, and an iPhone, iPad and Mac app built on top of it. It runs open-weight
Qwen2.5 models entirely on the device, with no network, no account and no data leaving
the device.

On a phone, generating text is limited by **memory bandwidth**, not arithmetic: every token
requires streaming the full set of weights through the CPU once. Rustie is designed around
that constraint, and attacks it on four fronts:

1. **Fewer bytes per weight.** Group-wise quantization at 5, 6 or 8 bits, with a per-group
   clipping search. Quality stays within about 1–2 % of the 16-bit original.
2. **More useful work per byte.** Hand-written ARM NEON integer kernels that operate directly on
   the packed weights, with no de-quantization pass.
3. **No idle cores.** A persistent thread pool with dynamic work stealing, so Apple's
   performance and efficiency cores both stay busy.
4. **Less resident memory.** An 8-bit KV cache and a memory-mapped "SSD mode" that lets the OS
   page weights in and out instead of holding them in RAM.

The result is a 0.5 B-parameter model that fits in 529 MB, a 1.5 B model in 1.32 GB, and
interactive speeds on devices with as little as 4 GB of RAM, including a four-core Cortex-A53
board.

---

## Contents

1. [Why decoding is a memory problem](#1-why-decoding-is-a-memory-problem)
2. [Why Rust](#2-why-rust)
3. [Architecture](#3-architecture)
4. [Group quantization](#4-group-quantization)
5. [Integer kernels and ARM NEON](#5-integer-kernels-and-arm-neon)
6. [Parallelism on heterogeneous cores](#6-parallelism-on-heterogeneous-cores)
7. [Memory: 8-bit KV cache and SSD mode](#7-memory-8-bit-kv-cache-and-ssd-mode)
8. [The complete LLM stack](#8-the-complete-llm-stack)
9. [Models](#9-models)
10. [Measured results](#10-measured-results)
11. [Demos](#11-demos)
12. [Limitations and roadmap](#12-limitations-and-roadmap)
13. [The app](#13-the-app)
14. [License and credits](#14-license-and-credits)

---

## 1. Why decoding is a memory problem

For a dense decoder-only transformer, generating one token computes a matrix–vector product with
every weight matrix of the model. Each weight is read once and used for exactly one
multiply-add. The arithmetic intensity is therefore about **2 FLOPs per weight read**, far
below what a modern CPU can sustain. The time per token is set by how fast the weights reach the
cores:

$$
\text{tokens/s} \;\lesssim\; \frac{B_\text{eff}}{S_\text{weights}}
$$

where $B_\text{eff}$ is the effective memory bandwidth and $S_\text{weights}$ is the number of
bytes streamed per token, which is roughly the size of the model file.

Two consequences follow, and both drive Rustie's design:

* **Halving the bytes per weight roughly doubles the speed ceiling.** Quantization is a speed
  feature, not only a storage one.
* **Once the bytes are in the cache, the kernel must not waste them.** Unpacking, converting to
  float and horizontal reductions all cost cycles that would otherwise be spent waiting on
  memory. Rustie computes directly on packed integers.

*Illustrative ceiling:* with 25 GB/s of effective bandwidth, the 529 MB Light model is bounded
at about 47 tokens/s, and the 1.32 GB Balanced model at about 19 tokens/s.

---

## 2. Why Rust

| Property | Why it matters on a phone |
|---|---|
| **No garbage collector, no runtime** | Token latency is deterministic. There are no collection pauses in the middle of a sentence. |
| **Zero dependencies** | The engine uses `std` only. The whole engine is about 6,700 lines that can be audited, and it cross-compiles to `aarch64-apple-ios`, `aarch64-apple-ios-macabi` and ARM Linux with no extra tooling. |
| **Memory safety by construction** | Buffers, KV cache and thread-shared state are checked by the compiler. `unsafe` is confined to SIMD intrinsics and `mmap`. |
| **`core::arch` intrinsics** | NEON kernels are written in Rust with `#[target_feature(enable = "neon")]`. They are tested against the portable path, not hand-assembled. |
| **Whole-program optimization** | `opt-level = 3`, `lto = true`, `codegen-units = 1` and `panic = "abort"` give small, inlined hot loops and no unwinding tables. |
| **C ABI out of the box** | The crate builds as a `staticlib` with a small C API (`rai_*`) that Swift calls directly through a bridging header. |

---

## 3. Architecture

```mermaid
flowchart LR
    A[Text] --> T[Byte-level BPE tokenizer<br/>Qwen2 pre-tokenization]
    T --> E[Embedding lookup<br/>8-bit]
    E --> L{{24–28 transformer layers}}
    L -->|RMSNorm → Q K V| R[RoPE]
    R --> ATT[GQA attention<br/>int8 KV cache]
    ATT --> O[Output projection]
    O --> F[RMSNorm → SwiGLU MLP]
    F --> L
    L --> H[LM head]
    H --> S[Sampler<br/>temperature · top-k · top-p<br/>repetition penalty · token masks]
    S -->|next token| T
    subgraph Kernels
      K1[Packed q5/q6/q8 weights] --> K2[int8 × int8 NEON dot products]
      K2 --> K3[Persistent thread pool]
    end
    ATT -.-> Kernels
    F -.-> Kernels
```

| Component | Responsibility |
|---|---|
| Tokenizer | Byte-level BPE tokenizer with Qwen2/GPT-4-style pre-tokenization and special tokens |
| Transformer | Llama/Qwen2 forward pass (RMSNorm, RoPE, GQA, SwiGLU), KV cache, session, sampler |
| Quantization and kernels | Group quantization formats, bit-plane packing, scalar and NEON matrix–vector kernels |
| GPTQ | Optional GPTQ (Hessian-aware) quantization with a calibration text |
| Thread pool | Persistent thread pool with dynamic task distribution |
| SSD mode | POSIX memory mapping for SSD mode |
| Model readers | `safetensors` and JSON readers used for conversion |
| C API | C API for iOS and macOS: load, chat turns, streaming generation, statistics |

---

## 4. Group quantization

Each weight row is split into groups of **32** values. Every group stores one scale (and, for
asymmetric 4-bit, a minimum) in **bf16**, plus one small integer per weight.

| Format | Bits per weight (incl. scale) | Use |
|---|---|---|
| `q8` | 8.5 | Near-lossless. Used for the smallest model and for embeddings. |
| `q6` | 6.5 | Default for 1.5 B models. |
| `q5` | 5.5 | Size-constrained devices. |
| `q4` (asym) | 5.0 | Supported, not the default. |
| `q4s` (sym) | 4.5 | Supported, optionally with GPTQ. |

**Clipping search.** For each group the quantizer tries several clipping thresholds for the
extreme values and keeps the one with the lowest reconstruction error. Outliers are not allowed
to stretch the scale for the other 31 weights.

**Why not 4 bits by default.** On models of 0.5–1.5 B parameters, 4-bit quantization raised
perplexity by 10–20 % in our tests. 6-bit stays within 1–2 %. Small models have less redundancy,
so every bit of precision counts. Rustie spends the extra bytes where the quality is, and wins
the speed back in the kernel.

**Bit-plane packing.** A 6-bit value does not align to a byte. Instead of a serial bitstream,
each group stores the **low 4 bits as nibbles** and the **high bits in a separate plane**,
arranged so that 16 values can be reconstructed with a handful of vector shifts, masks and ORs.
There is no per-element bit extraction.

---

## 5. Integer kernels and ARM NEON

Before each matrix–vector product, the input activation vector is itself quantized **per group
to int8**:

$$
x_j \approx s^{(x)}_g \, \hat{x}_j,\qquad \hat{x}_j \in [-127, 127]
$$

For a symmetric 5/6-bit weight group with scale $s^{(w)}_g$ and offset $o = -2^{b-1}$, the
group's contribution to the dot product is computed entirely in integers:

$$
\sum_{j\in g} w_j x_j \;=\; s^{(w)}_g\, s^{(x)}_g \Big(\sum_{j\in g} u_j\,\hat{x}_j \;+\; o \sum_{j\in g}\hat{x}_j\Big)
$$

The inner sum uses **`smull` / `sadalp`**, signed widening multiply and pairwise accumulate.
These are baseline ARMv8 NEON instructions available on every Apple chip and also on in-order
Cortex-A53 cores. Each row has a single horizontal reduction at the end.

* **Measured effect:** the 6-bit matrix–vector product went from **3.2 to 24.2 billion operations per
  second on one core (7.5×)**.
* **Correctness:** an automated test checks that the NEON kernel matches the portable kernel
  row by row.

---

## 6. Parallelism on heterogeneous cores

A naive implementation spawns threads for every matrix product, which is about 170 times per
token at tens of microseconds each. Rustie keeps a **persistent pool**:

* Workers spin briefly after a job, then sleep on a condition variable. Back-to-back products
  cost no thread creation.
* Rows are split into **about 4 tasks per thread**, taken dynamically from an atomic counter. Fast
  performance cores take more tasks and efficiency cores fewer. No core waits for a slow
  partner, which matters on Apple's big.LITTLE designs.
* The calling thread works too, so no core sits idle while the others compute.

* **Measured effect:** on a four-core Cortex-A53 board, generation went from **1.7 to 7.7
  tokens/s (4.5×)** with the pool alone.

---

## 7. Memory: 8-bit KV cache and SSD mode

### 8-bit KV cache

Keys and values grow linearly with the conversation. Rustie stores them as **int8 with one scale
per head per position**, a quarter of the memory of f32, with no measurable difference in the
answers.

| Model | Layers × KV heads × head dim | KV per token (int8 + scales) | 2,048-token context |
|---|---|---|---|
| Qwen2.5-0.5B | 24 × 2 × 64 | ≈ 6.5 KB | ≈ 13 MB *(f32: ≈ 50 MB)* |
| Qwen2.5-1.5B | 28 × 2 × 128 | ≈ 14.8 KB | ≈ 30 MB *(f32: ≈ 117 MB)* |

Grouped-query attention, with 2 KV heads, is exploited directly: attention scores are computed
against the int8 cache without expanding it.

### SSD mode: running from internal storage when RAM is not enough

When the device does not have enough free RAM for the model, Rustie does not refuse to run.
It moves the weights to the **internal SSD** and computes from there. The model file is
**mapped** instead of copied. Weights stay on flash storage, and the OS
brings into RAM only the pages being used. It can evict them under memory pressure and reload
them later. On iOS these pages count as file-backed cache, not as the app's own memory.

* **Measured:** the resident memory of the 1.5 B model dropped from **1.28 GB to 222 MB** right
  after loading.
* The app turns SSD mode on automatically only when free RAM is insufficient. With it, a model
  larger than the free memory still runs, slower but without crashing. Modern phone flash
  (several GB/s) keeps the slowdown moderate, because the hot layers stay cached.

---

## 8. The complete LLM stack

Rustie is not only a matrix kernel. Everything between the user's text and the streamed answer
is implemented in the crate, with no Python, no ONNX and no Core ML conversion.

* **Tokenizer:** a byte-level BPE with Qwen2 pre-tokenization rules, rewritten by hand. On 18
  test sentences in 5 languages, with accents, digits, emoji, code and newlines, its output is
  **identical** to the official Hugging Face `tokenizers` library.
* **Model:** RMSNorm, rotary position embeddings, grouped-query attention, SwiGLU MLP and tied
  embeddings. It is validated against an independent f64 reference implementation in the test
  suite.
* **Chat protocol:** a ChatML template (`<|im_start|>` / `<|im_end|>`) with a system prompt,
  multi-turn history kept in the KV cache, and automatic recovery when the context is full.
* **Sampling:** temperature, top-k (40), nucleus top-p and a repetition penalty. Each recent
  token is penalized **once**, and the penalty **is disabled inside fenced code blocks**, where
  repeating identifiers like `i` is correct. Inside code, sampling also becomes more
  conservative (temperature ≤ 0.2).
* **Language guard:** for European-language sessions, an optional mask removes CJK tokens, which
  stops small models from drifting into another script.
* **Streaming:** UTF-8-safe incremental decoding. Partial multi-byte characters are held back
  until complete.
* **Conversion pipeline:** `safetensors` → `.rai`, with quantization format, group size,
  embedding precision and optional GPTQ calibration.
* **Evaluation tools:** perplexity and top-1 agreement against the original model, logits
  inspection, and a speed and RAM benchmark. The app has a built-in benchmark that finds the
  fastest thread count on each device.
* **C API:** `rai_load`, `rai_add_message`, `rai_generate` (streaming callback),
  `rai_count_tokens`, `rai_context_left`, `rai_reset`, and memory and CPU statistics for the UI.

---

## 9. Models

All models are converted from official Qwen2.5 checkpoints (Apache 2.0).

| Tier | Base model | Format | File | Quality vs. original* | Target devices |
|---|---|---|---|---|---|
| **Light** | Qwen2.5-0.5B-Instruct | q8 | 529 MB | +0.9 % perplexity · 95.6 % top-1 agreement | every device, including 4 GB |
| **Balanced** | Qwen2.5-1.5B-Instruct | q6 | 1.32 GB | +1.3 % perplexity · 94.0 % top-1 agreement | 6 GB RAM and up |
| **Coder** *(optional download)* | Qwen2.5-Coder-1.5B-Instruct | q6 | 1.32 GB | n/a | programming tasks |

\* Measured on a 1,024-token text in English, Italian, French, German and Spanish. "Top-1
agreement" is the share of positions where the compressed model's most likely next token equals
the original model's.

**Automatic routing.** On devices with enough RAM, the app keeps Light and Balanced loaded and
routes each message. Greetings and short questions go to Light, which is about 3× faster.
Attachments, long texts and requests to explain, compare, calculate, write or translate go to
Balanced. Programming requests go to Coder when it is installed. In practice this means fewer
bits for easy questions, without keeping several precisions of the same model.

---

## 10. Measured results

| Measurement | Device | Result |
|---|---|---|
| 6-bit matrix–vector kernel, one core | MacBook Air (Apple silicon) | 3.2 → **24.2 GOPS** (7.5×) |
| End-to-end generation, 360 M model | MacBook Air | 35 → **165 tokens/s** (4.7×) |
| Generation, Balanced (1.5 B, q6) | MacBook Air | **44 tokens/s** |
| **Thread sweep, Light** | **iPhone 16** (in-app benchmark) | **56.5 tokens/s** (2 threads) · 50.4 (4) · 47.2 (6) |
| **Generation, Light** (0.5 B, q8, 529 MB) | **iPhone 16** | **44.2 tokens/s**, first word after 2.7 s |
| **Generation, Balanced** (1.5 B, q6, 1.32 GB) | **iPhone 16** | **18.0 tokens/s**, first word after 8.1 s |
| RAM with both models loaded | iPhone 16 | 1.81 GB of the 3.3 GB allowed to the app |
| Generation, 360 M model | iPhone 16 · iPad (A13, 4 GB) | **40–50 tokens/s** |
| Generation, small model | Arduino UNO Q (4× Cortex-A53) | **≈ 8 tokens/s**, 310 MB RAM |
| Thread pool alone | Arduino UNO Q | 1.7 → **7.7 tokens/s** |
| SSD mode, Balanced | MacBook Air | resident RAM 1.28 GB → **222 MB** |

**Method.** Generation speed is measured over the decode phase only, after the prompt has been
processed, with 4 threads unless noted. Quality is measured with the engine's comparison tool against the
original bf16 weights on the same text. The app also shows live tokens/s next to the model name.

**Reading the iPhone 16 numbers.** Multiply speed by file size and both models land on the same
effective bandwidth:

| Model | Bytes per token | Tokens/s | Effective bandwidth |
|---|---|---|---|
| Light | 0.529 GB | 44.2 | **23.4 GB/s** |
| Balanced | 1.32 GB | 18.0 | **23.8 GB/s** |

Two models that differ by 2.5× in size hit the same bandwidth. This is the signature of a
**memory-bound** engine: the kernels, the thread pool and the sampler add no measurable overhead,
and each token costs only the time it takes to read the weights. The thread sweep confirms it:
**two threads already saturate memory**, and extra threads only add contention. This is why the app
measures and picks the best thread count on each device. The fastest path to more speed is
therefore fewer bytes per token (quantization, speculative decoding), not more compute.

---

## 11. Demos

Videos showing Rustie running on iPhone, iPad and Mac will be added here soon.

---

## 12. Limitations and roadmap

**Limitations, stated plainly.**

* Small models know less than cloud models with hundreds of billions of parameters. They make
  more mistakes on rare facts and long multi-step reasoning.
* The prompt is processed one token at a time, so long attachments take longer to read than
  short questions.
* Supported architectures: Llama-family decoders with byte-level BPE (Qwen2, SmolLM2, Llama-style).
  There is no SentencePiece tokenizer and no sliding-window attention yet.

**Roadmap.**

* **Batched prefill:** matrix–matrix kernels for much faster reading of long inputs.
* **Speculative decoding:** Light drafts and Balanced verifies, for the larger model's quality at
  about 1.5–2× its speed. Both share the same tokenizer.
* **Mixed precision per layer:** sensitive layers at 8 bits, the rest at 5–6. The file format
  already supports it.
* **On-device retrieval (RAG)** over the user's documents and saved chats.
* **A ~3 B tier** for 8 GB devices.

---

## 13. The app

The engine powers **Rustie** for iPhone, iPad and Mac:

* Fully local: no account, no server, works in airplane mode.
* Attachments (text, PDF, code, photos with on-device OCR), dictation, and code blocks with
  syntax highlighting.
* **Coder** expansion with a terminal-style interface.
* Sensitive data (emails, IBANs, card numbers, passwords) is redacted before chats are saved.
* Optional web search: only the question is sent, and only when you ask for it.

*Rust never sleeps. Neither does our AI.*

---

## Support the project

Rustie is developed independently. If you find it useful, you can support its development:

<p>
  <a href="https://www.paypal.com/paypalme/ManuelCocomazzi370"><img alt="Donate with PayPal" src="https://img.shields.io/badge/Donate-PayPal-0070BA?logo=paypal&logoColor=white"></a>
</p>

**PayPal:** [paypal.me/ManuelCocomazzi370](https://www.paypal.com/paypalme/ManuelCocomazzi370)

<img src="paypal-qr.jpg" width="180" alt="PayPal QR code">

Stars ⭐, issues and pull requests help just as much.

## Contact

Questions, collaborations or press: **[rustie.ai.project@gmail.com](mailto:rustie.ai.project@gmail.com)**

---

## 14. License and credits

* Models: [Qwen2.5](https://huggingface.co/Qwen) by Alibaba Cloud, Apache License 2.0.
* Engine and app: © Manuel Cocomazzi.
