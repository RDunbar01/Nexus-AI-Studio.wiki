# Nexus AI

**Version 25**

A local AI workspace for importing supported language models and running chat through the custom WebGPU or Nexus.cpp inference engine.

**[Download the full application](https://github.com/RDunbar01/Nexus-AI-Studio/tree/main/releases/Candidate25)** · [Installation guide](https://github.com/RDunbar01/Nexus-AI-Studio/blob/main/releases/Candidate25/README_FIRST.txt) · [README](https://github.com/RDunbar01/Nexus-AI-Studio/blob/main/README.md)

The application needs its local service and complete package. This version has no standalone hosted HTML trial. The existing release directory retains the `Candidate25` identifier to keep published downloads and hashes valid; the product name is **Nexus AI**, **Version 25**. Candidate24 remains available for rollback. These releases are not enterprise or hardware certifications.

[English](https://github.com/RDunbar01/Nexus-AI-Studio/wiki/NEXUS-AI-Studio-(English)) · [Français](https://github.com/RDunbar01/Nexus-AI-Studio/wiki/NEXUS-AI-Studio-(French)) · [日本語](https://github.com/RDunbar01/Nexus-AI-Studio/wiki/NEXUS-AI-Studio-(Japanese)) · [한국어](https://github.com/RDunbar01/Nexus-AI-Studio/wiki/NEXUS-AI-Studio-(Korean))

## What it does

- Import local models and check the selected engine’s architecture, tokenizer and quantization support.
- Run local chat with explicit hardware profiles and capability-aware controls.
- Use native protocol 3 features: Stop, New Chat, session prefix caching, min-p and repetition controls.
- Inspect bounded diagnostics, rotating logs and registry recovery.
- Track model admission, resident weights, server health and chat readiness as separate states.

## Engineering contribution

Nexus AI brings custom browser and native inference paths into one local workspace. Its engineering contribution is the integration of model checks, controllable conversation state and inspectable diagnostics.

### Install and run locally

Download the complete release, retaining its directory structure. Keep `Nexus_AI_Data_001.nxd` and `Nexus_AI_Data_002.nxd`, each at most 10,000,000 bytes, with the manifest, installer, GUI, artwork and dependency helper. Use **CPython 3.10+**; recorded Linux checks used **3.12.14**, not every later version. Run `Install_Nexus_AI.py`, or `python Install_Nexus_AI.py --cli`; review the displayed plan before confirming. `--no-launch` installs without opening the app. [Installation instructions](https://github.com/RDunbar01/Nexus-AI-Studio/blob/main/releases/Candidate25/README_FIRST.txt).

The app requires the **full download and local loopback service**. Its HTML is not a standalone browser trial; the project Pages site is not a live Nexus AI Version 25 app. Python does not run inside the HTML. The independent **WebGPU and Nexus.cpp engines do not use a PyTorch backend**. WebGPU needs a compatible browser; Nexus.cpp needs a compatible built executable and, for Radeon acceleration, a supported compiler/HIP/driver setup. The optional desktop window requires `pywebview>=5,<7`.

### Changes and limits

Native protocol 3 adds session-scoped prefix caching, cooperative Stop, New Chat reset and min-p/repetition controls. Capability-aware settings, bounded diagnostics/metrics, rotating logs, durable registry recovery and outdated-runtime detection are included. **Rebuild existing native executables** to gain the new conversation features. Native batch remains one token per step; native Flash Attention and reduced-precision KV are not implemented. Browser and native capabilities differ.

### Choose a compatible model

[Mistral 7B Instruct v0.3](https://huggingface.co/mistralai/Mistral-7B-Instruct-v0.3) is a useful first model to consider only when the selected engine supports its exact architecture, tokenizer and quantization. The official download is **Safetensors, not ready-to-load GGUF**. For the GGUF loader, choose a trustworthy compatible GGUF conversion, check provenance/license and validate loading and chat readiness. Do not download every Safetensors shard expecting GGUF compatibility. Model admission, resident weights, server health and chat readiness are separate states; hardware profiles or GPU detection prove neither inference nor performance.

### Evidence and licensing

Focused Linux checks passed 65 Python test executions and seven browser scripts; package checks verified all 408 payload hashes. These are separate from the producer's broader logs. **Windows, HIP, physical Radeon/WebGPU and full-model quality/performance remain unqualified.** See the [current README](https://github.com/RDunbar01/Nexus-AI-Studio/blob/main/README.md) and [readiness boundaries](https://github.com/RDunbar01/Nexus-AI-Studio/blob/main/releases/Candidate25/ENTERPRISE_READINESS.md).

## Use and attribution

Rich Dunbar / Nexus Emerging Technology. Personal use and internal commercial testing and evaluation are permitted for Nexus-owned material. Distribution, modification, production deployment and other commercial use require express written consent. Third-party licenses and previously granted rights remain unchanged. [license](https://github.com/RDunbar01/Nexus-AI-Studio/blob/main/LICENSE) · [evaluation permission (English)](https://github.com/RDunbar01/Nexus-AI-Studio/blob/main/COMMERCIAL_EVALUATION_PERMISSION.md).

## Historical documentation · original 9–10 October text

The original text below is project history, not current installation, runtime or licensing guidance. Use the current Version 25 section above and its linked documentation.


# NEXUS AI Studio
### Local AI, shaped through hundreds of build–measure–learn iterations

> **Developed by Rich Dunbar with AI-assisted coding.**  
> NEXUS AI grew through hundreds of iterations: building, testing, capturing screenshots and diagnostics, learning from failures, and refining the application through user feedback.

**Browser-based inference · Optional voice and expression modules · Gated preference learning · Perplexity evaluation**

---

## 1. Why I built NEXUS AI

I wanted a customizable assistant that could run on my own hardware and fit my workflow.

My development began with **LM Studio**, then moved toward my own graphical interface and eventually a custom browser-based inference engine. I also wanted to reduce dependence on separately installed AI applications and the deployment constraints I encountered.

LM Studio deserves credit as part of that starting point. It provides local-model tools and APIs; the current NEXUS local runtime is a separate implementation. [LM Studio developer documentation](https://lmstudio.ai/docs/developer)

### A careful distinction about restrictions

Deployment rules depend on the organization, product and version. Three different things must not be conflated:

- **LM Studio:** a desktop application with its own terms.
- **llama.cpp:** inference software distributed under the MIT license.
- **Meta Llama:** model families whose weights have separate model-specific terms.

LM Studio removed its separate commercial-use contact requirement in July 2025. My development history should not be read as a claim that the former requirement still applies, or that all organizations prohibit these tools. [LM Studio announcement](https://lmstudio.ai/blog/free-for-work) · [llama.cpp license](https://github.com/ggml-org/llama.cpp/blob/master/LICENSE) · [Llama 3.3 license example](https://github.com/meta-llama/llama-models/blob/main/models/llama3_3/LICENSE)

### From executable packaging to HTML

In my workflow, distributing a desktop executable introduced friction around signing and security warnings. Moving to HTML made the interface easier for me to revise and reduced the need to distribute a separate Windows executable.

Windows SmartScreen considers application and publisher reputation; signing is not a guarantee that a new release will avoid warnings. Browser packaging also does not automatically establish organizational approval or waive security policies. [Microsoft SmartScreen documentation](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation)

---

## 2. Hundreds of iterations, not a single prompt

I began with a multi-file implementation that, in my account of the development process, grew to hundreds of files. I found a monolithic application structure faster and easier to coordinate for my AI-assisted editing workflow.

This is a project-specific development choice, not a claim that single-file software is universally faster or better.

```mermaid
flowchart LR
    A["Build a focused change"] --> B["Test and measure"]
    B --> C["Review screenshots and diagnostics"]
    C --> D["Learn from evidence and feedback"]
    D --> A
    B --> E["Regression checks"]
    E --> F["Working MVP"]
    F --> D

    style A fill:#123456,stroke:#38bdf8,color:#ffffff
    style B fill:#164e63,stroke:#22d3ee,color:#ffffff
    style D fill:#312e81,stroke:#a5b4fc,color:#ffffff
    style F fill:#14532d,stroke:#4ade80,color:#ffffff
```

AI helped with implementation and debugging. I supplied the direction, exercised the workflows and used the results to guide the next revision.

A working **minimum viable product** creates something real to test. It is followed by further refinement: clearer controls, better diagnostics, reliable saving, compatibility checks and feedback-driven changes.

### What “monolithic” means here

The main interface and application logic are delivered together in an HTML file using HTML, CSS and JavaScript.

The complete offline package still contains **separate model weights, runtime assets and worker resources**. A single HTML entry point does not mean all neural models are embedded inside that file.

The trade-offs include larger files, harder navigation and the need for disciplined testing. AI context limits still apply.

---

## 3. The current application architecture

The inspected local language-model runtime uses custom **JavaScript, WebGPU and WGSL** code. It does not require LM Studio or llama.cpp in its normal local inference path.

Optional online API backends are separate. A local static-file server may be needed for browser-origin requirements; that is different from requiring an LLM server.

```mermaid
flowchart TD
    U["User interface"] --> L["Local WebGPU LLM runtime"]
    U --> R["Memory and retrieval"]
    U --> V["Optional expression module"]
    U --> S["Separate speech modules"]
    L --> A["Optional output-head adapter"]
    A --> E["Held-out evaluation and promotion gates"]
    V --> C["Optional cautious tone cue"]
    C --> L

    style L fill:#123456,stroke:#38bdf8,color:#ffffff
    style V fill:#312e81,stroke:#a5b4fc,color:#ffffff
    style S fill:#164e63,stroke:#22d3ee,color:#ffffff
    style E fill:#14532d,stroke:#4ade80,color:#ffffff
```

Memory, retrieval and prompt customization can change responses without changing model weights. Actual adapter training is a distinct path.

---

## 4. Which models have implemented support?

**Implemented support is not the same as full hardware qualification.** Admission depends on the exact architecture, tensor layout, tokenizer, chat template and available memory.

| Family or profile | Implemented scope | Evidence boundary |
|---|---|---|
| SmolLM / SmolLM2 | Constrained GGUF dense routes, including base and Instruct profiles | Historical real-model numerical checks cover exact SmolLM2-135M F16 and Q8 files; other sizes are not fully qualified |
| Mistral-7B-v0.3 | Inspected base-completion text profile | Tokenizer and reduced numerical checks |
| Mistral-Small-3.2-24B-Instruct-2506 | Inspected text profile | Header, tokenizer and reduced-graph checks; no full 24B run |
| Ministral-3-14B-Reasoning-2512 | Inspected reasoning-text profile | Reduced numerical, template and rotary checks |
| Qwen2 / Qwen2.5 / Qwen3 | Constrained dense text routes | Does not establish compatibility with every variant or size |
| Gemma 3 | Separate text graph | Real header/tokenizer inspection and synthetic numerical checks; no full 27B output qualification |
| GPT-oss-20B | Custom mixture-of-experts graph | Synthetic tests; no complete 20B hardware run |
| GPT-oss-120B | Explicit future-hardware gate | Not qualified for the declared 20 GiB GPU / 32 GiB RAM setup |
| Qwen2.5-VL-7B | Exact text/still-image profile with matching local vision companion | Reduced synthetic tests; no complete 7B image-conditioned qualification |
| Custom LittleBit | Supported packed-factor format | Exact metadata and encoding required |

GGUF is a container, not a guarantee of universal compatibility. Arbitrary architectures, split GGUF, unsupported quantization layouts and general PyTorch/Safetensors loading are outside the inspected loader contract.

Upstream model capabilities also do not automatically become application capabilities. For example, this build's ordinary allocated context cap is 4,096 tokens.

Model research and credit: [SmolLM2](https://arxiv.org/abs/2502.02737) · [Gemma 3](https://arxiv.org/abs/2503.19786) · [Qwen2.5-VL](https://arxiv.org/abs/2502.13923) · [GPT-oss model card](https://deploymentsafety.openai.com/gpt-oss)

---

## 5. Vision: expression-aware interaction, with limits

The current camera module performs **face detection and facial-expression classification**, not identity recognition.

It uses:

- **YuNet** for face detection and landmarks.
- **ProgressiveTeacherFER with a MobileFaceNet backbone** for expression classification.
- **ONNX Runtime Web**, running in a separate single-threaded WASM CPU worker.

This is separate from the language model's WebGPU engine.

The classifier has seven categories: angry, disgust, fearful, happy, neutral, sad and surprised. The interface presents tentative labels such as **“sad-like”** or **“surprise-like.”** There is no camera-derived “excited” class.

Quality checks, confidence-score thresholds, repeated estimates and a five-second expiry help the application abstain when evidence is unsuitable. These heuristics are not calibrated guarantees about a person's feelings.

### How it can change a response

With explicit consent and an optional, default-off local-chat setting, a recent expression estimate can add a cautious system-prompt cue.

That cue tells the assistant to:

- Treat the estimate as uncertain.
- Prefer the user's actual words.
- Adjust tone gently if useful.
- Ask rather than assume.
- Avoid inferring identity, intentions, diagnosis or risk.

A separately selected, self-reported mood takes precedence and has explicit tone rules.

I describe this as **programmed affect-sensitive response adaptation**. It is not evidence that the system understands inner feelings or possesses emotional intelligence in a validated psychological sense.

Affective computing supplies relevant research context, while research on facial expression warns against treating facial movements as a reliable one-to-one reading of emotion. [Picard: Affective Computing—Challenges](https://www.media.mit.edu/publications/affective-computing-challenges/) · [Barrett et al.: Emotional Expressions Reconsidered](https://www.psychologicalscience.org/publications/emotional-expressions-reconsidered-challenges-to-inferring-emotion-from-human-facial-movements.html)

Camera-derived contexts are excluded from automatic adapter-training capture. The expression feature does not intentionally retain face galleries or expression histories. Separately enabled online services have their own data flows.

---

## 6. Voice: output and input are separate

### Local speech output

The complete package includes **Kokoro-82M ONNX Q8** assets, the Bella and Fenrir voices, an English phonemizer/dictionary and an ONNX Runtime worker.

After importing the included pack into browser storage, this route synthesizes speech locally. The integrated pack is **English-only**; translating this wiki does not add speech-language support. [Kokoro model card](https://huggingface.co/hexgrad/Kokoro-82M)

### Speech input

No speech-recognition model is bundled.

Strict offline recognition requires compatible browser on-device recognition and an already installed language pack. If unavailable, it fails rather than silently switching to cloud recognition.

With strict offline disabled, browser recognition or a separately configured API may use an online service.

**Offline speech output does not automatically make speech input offline.**

---

## 7. Learning from approved interactions

The current application contains genuine **output-head LoRA-style adaptation**.

The base GGUF, transformer blocks and input embeddings remain frozen. Trainable low-rank matrices modify the output logits. Frozen forward computation uses WebGPU; the adapter gradients and optimizer run in JavaScript on the CPU.

The learning paths include:

- **DPO-style preference optimization** using approved preferred/rejected answers.
- **Cross-entropy training** using approved positive answers.
- A separate reviewed teacher-generated corpus workflow.

LoRA describes the adaptation mechanism. DPO describes a preference-learning objective. Neither justifies calling every interaction a reinforcement-learning update. This build does not establish a PPO-based online RLHF loop. [LoRA](https://arxiv.org/abs/2106.09685) · [Direct Preference Optimization](https://arxiv.org/abs/2305.18290)

### Controlled adaptation, not automatic growth after every message

The Learning interface exposes training, evaluation and activation controls. End Session can also attempt optional training when approved eligible data and a verified supported model are ready.

Promotion requires held-out and regression checks. Users can end without training, and failures preserve the previous adapter.

Checkpoints are tied to model and runtime identities. Camera-influenced and explicit image-question contexts are excluded from automatic capture.

“The model grows as I interact with it” is best understood as **approved examples and optional adapter updates accumulating over time**. The base model does not gain parameters, and improvement is not guaranteed.

Retrieval-based memory is another mechanism entirely. It supplies context without retraining weights. [Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401)

---

## 8. Measuring change with perplexity

The application implements teacher-forced next-token scoring and calculates:

**Perplexity = exp(total negative log-likelihood ÷ scored tokens).**

It tracks evaluation identity, including the text, tokenization, model, runtime, adapter and context settings. Meaningful before/after comparisons require the same evaluation protocol.

This can help assess a compatible adapter's effect. It is not a direct measure of factual accuracy, reasoning, emotional understanding or overall intelligence.

A lower score on training material can reflect memorization. Use genuinely held-out data and task evaluations as well.

---

## 9. What testing establishes

### My workbench experience

I report testing NEXUS development builds on my **AMD Radeon RX 7900 XT, Windows 11 and Microsoft Edge**.

That is my development experience. It should not be presented as an independently reproduced hardware benchmark of every supported backend or the exact latest build.

### Code and software evidence

The inspected build contains working preference-learning math, optimizer updates, model-identity checks and a perplexity evaluator. Focused synthetic tests checked gradients, frozen data partitions and evaluation-window coverage.

Historical real SmolLM2 checks used limited prefix positions on software CPU/Vulkan. Expression receipts cover model execution and non-face abstention; voice receipts cover synthesis. They do not establish real-face accuracy, full browser-device reliability or physical Radeon performance.

**Academic papers explain the methods. They do not certify NEXUS AI's implementation or reproduce its benchmarks.**

### Version boundary

This page describes the application packaged on **October 9, 2026**, inspected on **October 10, 2026**.

Application SHA-256:

```text
1a1d6eb77958a8b276607843eb446a391d887c65612c5acfabb301ac7daca465
```

Features from standalone Nexus Adapter Studio, Foundry and Recovery applications must not be attributed to this build unless their integration is separately verified.

---

## 10. Attribution, licensing and contribution

My contribution is the NEXUS application, custom integration, interface, runtime work and iterative development workflow. Model creators and upstream contributors retain credit for their work.

Relevant dependencies include:

- Kokoro: hexgrad, with ONNX conversion by ONNX Community/Xenova.
- YuNet: Shiqi Yu and contributors.
- ProgressiveTeacherFER: Jing Jiang; preserved ONNX implementation credit to Chengrui Wang.
- ONNX Runtime: Microsoft and contributors.
- HeadTTS language modules: Mika Suominen.
- CMU pronunciation dictionary: Carnegie Mellon University.

The inspected application package declares **UNLICENSED**. Open-source dependencies do not automatically give the whole application an open-source license. Consult the repository's actual license before claiming redistribution or commercial permissions.

The expression package preserves upstream declarations, but exact checkpoint-license and training-data provenance questions remain unresolved. Those must be resolved before making unrestricted-use claims.

**Build. Measure. Learn. Verify. Refine.**

*Rich Dunbar · NEXUS Emerging Technology*