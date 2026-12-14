# Mackenzie Arevalo

AI safety researcher and builder at [Mac Labs AI](https://github.com/Mac-Labs-AI)!

I work on interpretability, unlearning, abstention and epistemics, world models (JEPA-style), and how models behave toward users. A longer list of projects is on my [portfolio](https://mso-docs.github.io/mac-portfolio/).

## Now

Research participant, [SPAR Fall 2026](https://sparai.org/projects/f26/reckqc5o81AtSxOFU/) (moral shadowbanning in conversational AI).

Researching JEPA-style world models for time-series event forecasting in a research collaboration, including how event-probability forecasts should be calibrated when event rates change, and building on [KITE](https://arxiv.org/abs/2610.12738). In progress.

## Research

**Unlearning vs. Hiding** (Lexsi AI Safety and Alignment Hackathon, Track 2b; placed in the top 25%). Audits whether RMU unlearning erases or just hides facts in Tiny Aya (3.35B).
[Site](https://mso-docs.github.io/Lexsi-Unlearning/) · [Paper](https://mso-docs.github.io/Lexsi-Unlearning/downloads/Lexsi-Unlearning-paper.pdf) · [Code](https://github.com/mso-docs/Lexsi-Unlearning) · [Video](https://youtu.be/BuCfLNA-gfc)

**A Linear Answerability Signal That the Model Does Not Act On** (participant, Apart AI x Epistemics sprint). A linear probe finds a signal for answerability in Phi-3.5-mini's hidden states that the model's output does not follow, with probe AUROC 0.906 at layer 18 on SQuAD 2.0.
[Site](https://mso-docs.github.io/Apart-Epistemics/) · [Paper](https://mso-docs.github.io/Apart-Epistemics/downloads/Apart-Epistemics-paper.pdf) · [Code](https://github.com/mso-docs/Apart-Epistemics) · [Video](https://youtu.be/og3AKyBByQw)

## Tools

**DocsNavigator MCP.** An MCP server with a Gradio app that answers questions over documentation files, using full-text search, a language model, and OCR for scanned PDFs and images.
[Project page](https://mso-docs.github.io/Docs-Navigator/) · [Space](https://huggingface.co/spaces/mackenzietechdocs/DocsNavigatorMCP) · [Code](https://github.com/mso-docs/Docs-Navigator)

**Docs Navigator MCP: SUSE Edition** (SUSE Hack Week 25). Searches, summarizes, and answers questions over SUSE, Rancher, K3s, and RKE2 documentation with local open-source models. An independent project, not an official SUSE product.
[Project page](https://mso-docs.github.io/Docs-Navigator-MCP-SUSE-Edition/) · [Space](https://huggingface.co/spaces/mackenzietechdocs/DocsNavigatorMCP-SUSE) · [Code](https://github.com/mso-docs/Docs-Navigator-MCP-SUSE-Edition)

**hidden-char-scan** ([SUSE Hack Week 26](https://hackweek.opensuse.org/26/projects/hidden-char-scan)). A Python command-line detector for hidden, bidirectional, and lookalike Unicode characters already present in files that AI agents read. It reports them and never rewrites files. An independent project, not an official SUSE product.
[Project page](https://mac-labs-ai.github.io/hidden-char-scan/) · [Space](https://huggingface.co/spaces/mackenzietechdocs/hidden-char-scan) · [Code](https://github.com/Mac-Labs-AI/hidden-char-scan)

**HealixPath** (Hugging Face MCP 1st Birthday, with DevRubenArevalo). An MCP health assistant that runs on free open models; visitors sign in with Hugging Face.
[Project page](https://mso-docs.github.io/HealixPath/) · [Space](https://huggingface.co/spaces/mackenzietechdocs/HealixPath) · [Frozen submission](https://huggingface.co/spaces/MCP-1st-Birthday/TeamHealix) · [Code](https://github.com/mso-docs/HealixPath)

## Hackathons

[26 public hackathon projects](https://mso-docs.github.io/mac-portfolio/hackathons/) since August 2025.

**NeurIPS 2026 paper reproductions** ([Reproduce with ML Intern: NeurIPS 2026 papers](https://huggingface.co/Neurips-2026-MLIntern-Repro), Hugging Face). Five submitted reproductions, each with a logbook Space and an interactive explainer:

- **JensUn, Unlearning That Lasts** (arXiv 2509.02820), partially reproduced. [Reproduction](https://huggingface.co/spaces/mackenzietechdocs/repro-2509.02820-jensun) · [Explainer](https://huggingface.co/spaces/mackenzietechdocs/explainer-2509.02820-jensun) · [Code](https://github.com/Mac-Labs-AI/repro-2509.02820-jensun)
- **LTD, Forgetting Has Neighbors** (arXiv 2605.31317), partially reproduced. [Reproduction](https://huggingface.co/spaces/mackenzietechdocs/repro-2605.31317-forgetting-has-neighbors) · [Explainer](https://huggingface.co/spaces/mackenzietechdocs/explainer-2605.31317-forgetting-has-neighbors) · [Code](https://github.com/Mac-Labs-AI/repro-2605.31317-forgetting-has-neighbors)
- **CLReg, Contrastive Representation Shaping for LLM Unlearning** (arXiv 2601.22028), reproduced. [Reproduction](https://huggingface.co/spaces/mackenzietechdocs/repro-2601.22028-clreg) · [Explainer](https://huggingface.co/spaces/mackenzietechdocs/explainer-2601.22028-clreg) · [Code](https://github.com/Mac-Labs-AI/repro-2601.22028-clreg)
- **MindGuard, Guardrail Classifiers for Multi-Turn Mental Health Support** (arXiv 2602.00950), reproduced. [Reproduction](https://huggingface.co/spaces/mackenzietechdocs/repro-2602.00950-mindguard) · [Explainer](https://huggingface.co/spaces/mackenzietechdocs/explainer-2602.00950-mindguard) · [Code](https://github.com/Mac-Labs-AI/repro-2602.00950-mindguard)
- **MUNKEY, Models Designed to Forget** (arXiv 2603.15033), partially reproduced. [Reproduction](https://huggingface.co/spaces/mackenzietechdocs/repro-2603.15033-munkey) · [Explainer](https://huggingface.co/spaces/mackenzietechdocs/explainer-2603.15033-munkey) · [Code](https://github.com/Mac-Labs-AI/repro-2603.15033-munkey)

Also public from the same hackathon: [Explaining Own Computations](https://huggingface.co/spaces/mackenzietechdocs/repro-2511.08579-explain-own-computations) (arXiv 2511.08579, verified), [Thinking Tokens](https://huggingface.co/spaces/mackenzietechdocs/repro-2606.25013-thinking-tokens-safety) (arXiv 2606.25013, verified), [Training-Free Task Vectors](https://huggingface.co/spaces/mackenzietechdocs/repro-2609.09054-training-free-task-vectors) (arXiv 2609.09054, verified), [Neural Chameleons](https://huggingface.co/spaces/mackenzietechdocs/repro-2512.11949-neural-chameleons) (arXiv 2512.11949, inconclusive), and falsification checks of [Soft Contamination](https://huggingface.co/spaces/mackenzietechdocs/repro-2602.12413-soft-contamination) (arXiv 2602.12413) and [CACC](https://huggingface.co/spaces/mackenzietechdocs/repro-2610.32235-cacc) (arXiv 2610.32235).

**Do Errors in an LLM Threat Profile Become Gaps in a Threat Model?** (participant, [Threat Intelligence & Threat Modelling Hackathon](https://apartresearch.com/sprints/threat-intelligence-threat-modelling-2026), Apart Research and SL5). Checks whether errors in an LLM-written threat profile of a publicly attributed actor become wrong gaps when the profile is mapped onto attack vectors against model weights. The report and code are not public yet.

**Control-Topology Inference Under Friction** (participant, Rogue AI: Early Warning & Attribution Hackathon, Track 3: Attribute, Apart Research, December 2026). Can an outside observer infer how an AI agent is overseen from its behavior? Submitted; under infohazard review. Details after review.

## Links

[LinkedIn](https://www.linkedin.com/in/mackenzieoc) | [Hugging Face](https://huggingface.co/mackenzietechdocs)

## GitHub activity

More than **2,000 commits in 2026** across AI engineering, data engineering, research, and developer tooling.

<div align="center">

![Profile views](https://komarev.com/ghpvc/?username=mso-docs)

![GitHub streak stats for mso-docs](https://streak-stats.demolab.com/?user=mso-docs&theme=dark)

</div>
