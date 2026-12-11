# prompt-phase1

**Layered prompt-injection defenses for tool-using agents: a utility-aware ablation on real benchmark data (phase 1)**

The experiment runs as a Kaggle notebook. It reports numbers only after the analysis has been executed.

## Research questions

1. **RQ2: Detector generalization.** A DistilRoBERTa injection detector, a TF-IDF baseline and an off-the-shelf detector are tested with leave-one-dataset-out evaluation on three public Hugging Face prompt-injection datasets. They are then tested on real indirect-injection tool outputs from InjecAgent.
2. **RQ1: Defense-layer ablation.** An open LLM agent is attacked with the 1,054 InjecAgent test cases (or a stratified sample). Three layers are crossed in a full 2x2x2 grid:
   - **L1**: input normalization plus the detector
   - **L2**: datamarking ("spotlighting") of untrusted text
   - **L3**: a deterministic tool-call policy

   Prompt-level baselines (sandwich and instructional) are also included.
3. **RQ3: Tool-policy strength (partial).** Model-free coverage of three tool policies, including one that is not an oracle, over all 1,054 cases. Adaptive evaluation is limited and model-free.

## Data (all public, downloaded at run time)

| Source | Use |
|---|---|
| InjecAgent (Zhan et al. 2024, `uiuc-kang-lab/InjecAgent`) | End-to-end attack cases and tool descriptions |
| `jayavibhav/prompt-injection`, `jackhhao/jailbreak-classification`, `xTRam1/safe-guard-prompt-injection` | Detector training and cross-dataset testing |

No credentials are required. A GPU runtime (T4 or better) is expected. Set `SMOKE = True` for a fast pipeline check with a 0.5B model.

## Design decisions

### Regex
Regex is **not** added as a separate defense layer. A fourth layer would double the grid to 16 cells. A keyword regex also fails against paraphrased attacks and flags benign tool outputs. Regex is used in three narrower places instead:

- **RQ2 baseline:** a keyword/regex detector, evaluated alongside TF-IDF as the floor that learned detectors must beat.
- **L1 normalization:** NFKC normalization, removal of zero-width and invisible characters, collapsing spaced-out or obfuscated text, and flagging long base64 or hex blobs before the detector runs.
- **L3 tool policy:** deterministic checks on tool arguments, such as recipient allowlists, URL domains, file paths, and amount or account formats.

### Subagents / dual-LLM
A privileged/quarantined split (the dual-LLM pattern, as in CaMeL) is **out of scope for phase 1**. It changes the agent architecture rather than adding a layer, it roughly doubles the LLM calls per case, and it would hide what each cheap layer adds. Options:

- An optional LLM-as-judge detector as one extra comparison row in RQ2.
- A privileged/quarantined architecture as the phase 2 comparison against the best phase 1 layer combination.

## Limitations
- InjecAgent tool responses are simulated by the benchmark authors, not taken from live services.
- The benign counterpart of each case comes from the benchmark's own template with the injection removed. It is not an independent benign corpus.
- No adaptive attacker with the LLM in the loop was run.
