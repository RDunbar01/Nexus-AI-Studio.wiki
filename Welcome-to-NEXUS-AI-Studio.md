# Welcome to NEXUS AI Studio
### Local AI. A custom interface. Continuous, evidence-led development.

**Developed by Rich Dunbar with AI-assisted coding and hundreds of build–measure–learn iterations.**

NEXUS AI Studio brings custom browser-based inference, optional voice and expression modules, retrieval-based memory, controlled adapter learning and perplexity evaluation into one application.

## 🌐 Available languages

The project documentation is available in:

- **English**
- **Français — French**
- **한국어 — Korean**
- **日本語 — Japanese**

Select your preferred language from the wiki’s page list. Each version covers the development history, architecture, implemented model support, learning features, testing evidence, limitations and research credits.

La documentation française présente le développement, l’architecture, les fonctionnalités, les limites et les références scientifiques.

한국어 문서에서는 개발 과정, 아키텍처, 기능, 한계와 연구 출처를 확인할 수 있습니다.

日本語版では、開発の経緯、構成、機能、制約、研究の出典をご覧いただけます。

## 💡 Why I created it

I wanted a customizable assistant that could run on my own hardware and fit my workflow.

Development began with LM Studio, progressed through a custom graphical interface and evolved into my own browser-based inference implementation. Moving from executable packaging toward HTML made interface changes and distribution easier for my development process.

The current local inference path uses custom JavaScript, WebGPU and WGSL code without requiring LM Studio or llama.cpp. Optional online services are separate.

## 🔁 Hundreds of iterations

This project grew through repeated implementation, testing, screenshots, diagnostic information and end-user feedback.

```mermaid
flowchart LR
    A["Build"] --> B["Test and measure"]
    B --> C["Learn from evidence"]
    C --> D["Refine"]
    D --> A
    E["User feedback"] --> C
    F["Screenshots and diagnostics"] --> B

    style A fill:#123456,stroke:#38bdf8,color:#ffffff
    style B fill:#164e63,stroke:#22d3ee,color:#ffffff
    style C fill:#312e81,stroke:#a5b4fc,color:#ffffff
    style D fill:#14532d,stroke:#4ade80,color:#ffffff
```

A working minimum viable product provides something real to test. Continued feedback and regression checks guide improvements in reliability, clarity and capability.

The main interface and logic share an HTML entry point. The complete offline package also contains separate neural-model and runtime assets.

## 🧰 Explore the capabilities

| Area | What the inspected build implements |
|---|---|
| Local inference | Custom WebGPU execution for specifically supported model profiles |
| Memory and retrieval | Context supplied without necessarily changing model weights |
| Speech output | Included English Kokoro voice pack for local synthesis |
| Speech input | Browser-dependent recognition; strict offline support has additional requirements |
| Expression-aware interaction | Optional, uncertain expression cues for cautious tone adaptation |
| Preference learning | Approved text examples and output-head LoRA-style adaptation |
| Evaluation | Held-out promotion checks and protocol-aware perplexity scoring |

## 🧠 Learning with controls

The app can adapt an output-head adapter using approved answers and preference pairs. The base model and transformer blocks remain frozen.

Training, evaluation and activation controls help keep changes deliberate. Optional end-of-session learning can run when eligible approved data and a verified supported model are ready. New adapters must pass evaluation gates before promotion.

**Ordinary conversation does not automatically retrain the whole model, add parameters or guarantee better performance.**

## 👁️ Expression cues, with uncertainty

The camera module estimates facial-expression categories. It does not establish a person's inner feelings, identity, intentions or mental health.

An optional, default-off local-chat feature can use a recent estimate as a cautious prompt cue. The user's own words and self-reported mood take precedence. Camera-influenced contexts are excluded from automatic adapter-training capture.

## 🔊 Voice and offline operation

The included Kokoro route provides local English speech output after its assets are imported.

Speech recognition is a separate feature. Strict offline recognition requires compatible on-device browser support and an installed language pack.

**Offline output does not automatically mean offline input.** Online API and browser-service options must be considered separately.

## 📊 Evidence and compatibility

Implemented support is specific to model architecture, tensor format, tokenizer, template and memory requirements. A model name in the interface does not establish full compatibility.

The detailed pages distinguish:

- Implemented code paths
- Synthetic and numerical software checks
- Limited historical real-model checks
- My reported Radeon RX 7900 XT, Windows 11 and Microsoft Edge workbench experience
- Features and hardware combinations still needing validation

Perplexity can help compare compatible checkpoints under identical conditions. It is not a complete measure of intelligence, factual accuracy or reasoning.

## 📚 Research, attribution and licensing

The detailed documentation credits LM Studio, model creators, LoRA, direct preference optimization, retrieval-augmented generation, affective-computing research and the vision and voice dependencies.

Academic citations explain the underlying methods. They do not certify NEXUS AI's implementation or performance.

The inspected application package declares **UNLICENSED**, and some expression-model provenance questions remain unresolved. Consult the repository's actual licensing information before assuming redistribution or commercial-use permissions.

## 💬 Help improve the next iteration

Useful feedback includes:

1. Application version and browser.
2. Hardware, driver and backend details.
3. Exact model and quantization.
4. Reproduction steps.
5. Expected and observed behavior.
6. Relevant screenshots and diagnostic logs.

Remove private prompts, personal information and secrets before sharing.

---

**Build. Measure. Learn. Verify. Refine.**

*Rich Dunbar · NEXUS Emerging Technology*