## Candidate25 · 2026-10-22

[Published package / Paquet publié / 公開パッケージ / 공개 패키지](https://github.com/RDunbar01/Nexus-AI-Studio/tree/main/releases/Candidate25) · [4e4639cf](https://github.com/RDunbar01/Nexus-AI-Studio/commit/4e4639cf4f2ebf00e5198a57f4e2a0682107074f)

### English

Candidate25 is published as a single-user hardening candidate, not an enterprise-approved release. Download the complete package, including both matching `.nxd` parts, and use CPython 3.10+ with the local loopback service. The HTML/Pages site is not a standalone Candidate25 browser trial. Nexus uses independent WebGPU/Nexus.cpp engines, not PyTorch; existing native executables need rebuilding for protocol 3 conversation features. Windows, HIP, physical GPU and full-model qualification remain outstanding. Nexus-owned software is for personal, non-commercial use only; other use, modification or redistribution requires express written consent. Third-party licenses and previously granted or legally protected rights remain unchanged. [Current English installation, model, validation and license guidance](https://github.com/RDunbar01/Nexus-AI-Studio/wiki/NEXUS-AI-Studio-(English)).

### Français

Candidate25 est publiée comme version candidate renforçant la fiabilité en usage individuel, sans approbation pour l'entreprise. Téléchargez le paquet complet, avec les deux parties `.nxd` correspondantes, et utilisez CPython 3.10+ avec le service local sur l'interface de bouclage. Le HTML/site Pages n'est pas une démonstration Candidate25 autonome dans le navigateur. Nexus utilise ses moteurs indépendants WebGPU/Nexus.cpp, sans PyTorch ; recompilez les exécutables natifs existants pour les fonctions de conversation du protocole 3. La qualification Windows, HIP, GPU physiques et modèles complets reste à réaliser. Le logiciel appartenant à Nexus est réservé à l'usage personnel non commercial ; tout autre usage, modification ou redistribution exige un consentement écrit exprès. Les licences des tiers et les droits déjà accordés ou protégés par la loi restent inchangés. [Guide actuel en français : installation, modèles, validation et licence](https://github.com/RDunbar01/Nexus-AI-Studio/wiki/NEXUS-AI-Studio-(French)).

### 日本語

Candidate25 は単一ユーザー向けの信頼性強化候補版として公開されており、企業導入が承認された版ではありません。対応する両方の `.nxd` パーツを含む完全なパッケージをダウンロードし、CPython 3.10 以降とローカルのループバックサービスを使用してください。HTML/Pages サイトは単独で動く Candidate25 のブラウザー体験版ではありません。Nexus は PyTorch ではなく独自の WebGPU/Nexus.cpp エンジンを使用します。プロトコル 3 の会話機能には既存のネイティブ実行ファイルの再ビルドが必要です。Windows、HIP、実機 GPU、フルモデルの検証は未完了です。Nexus が権利を持つソフトウェアは個人的・非商用の利用のみが認められ、その他の利用・改変・再配布には明示的な書面による同意が必要です。第三者のライセンス、以前に付与された権利、法律で保護された権利は変更されません。[現在の日本語ガイド：インストール・モデル・検証・ライセンス](https://github.com/RDunbar01/Nexus-AI-Studio/wiki/NEXUS-AI-Studio-(Japanese))。

### 한국어

Candidate25는 단일 사용자 환경의 안정성을 강화한 후보 버전으로 공개되었으며, 기업 배포 승인을 받은 릴리스가 아닙니다. 해당 릴리스의 `.nxd` 파트 두 개를 포함한 전체 패키지를 다운로드하고 CPython 3.10 이상과 로컬 루프백 서비스를 사용하세요. HTML/Pages 사이트는 독립형 Candidate25 브라우저 체험판이 아닙니다. Nexus는 PyTorch가 아닌 독립 WebGPU/Nexus.cpp 엔진을 사용하며, 프로토콜 3 대화 기능에는 기존 네이티브 실행 파일의 재빌드가 필요합니다. Windows, HIP, 실제 GPU 및 전체 모델 검증은 아직 완료되지 않았습니다. Nexus가 권리를 보유한 소프트웨어는 개인적·비상업적 용도로만 사용할 수 있으며, 다른 이용·수정·재배포에는 명시적인 서면 동의가 필요합니다. 제3자 라이선스와 이전에 부여되었거나 법적으로 보호되는 권리는 변경되지 않습니다. [현재 한국어 안내: 설치, 모델, 검증 및 라이선스](https://github.com/RDunbar01/Nexus-AI-Studio/wiki/NEXUS-AI-Studio-(Korean)).

## Historical welcome / Accueil historique / 過去の案内 / 과거 환영 안내

The original 9–10 October text below is preserved as history, not current installation, runtime or licensing guidance. Use the current language pages above for Candidate25.

Le texte original des 9–10 octobre ci-dessous est conservé comme historique, et non comme instructions actuelles d'installation, d'exécution ou de licence. Pour Candidate25, utilisez les pages linguistiques actuelles ci-dessus.

以下の10月9～10日の元の本文は歴史資料であり、現在のインストール・実行環境・ライセンスの案内ではありません。Candidate25 については、上記の各言語の現行ページを参照してください。

아래의 10월 9~10일 원문은 역사적 기록이며, 현재 설치·실행 환경·라이선스 안내가 아닙니다. Candidate25에는 위의 각 언어별 현재 페이지를 사용하세요.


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