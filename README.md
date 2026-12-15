# primorLee

Open-source contributor focused on AI agents, multimodal learning, world models, and reliable machine-learning infrastructure.

专注于 AI Agent、多模态学习、世界模型，以及可靠的机器学习基础设施。

### Focus · 方向

- AI agents and workflow reliability · Agent 与工作流可靠性
- Multimodal model training and inference · 多模态模型训练与推理
- World models and reinforcement-learning systems · 世界模型与强化学习系统
- ML data pipelines and infrastructure correctness · 机器学习数据管线与基础设施正确性

### Projects · 项目

| Project | What it is |
|---|---|
| [JEV-WAM](https://github.com/primorLee/JEV-WAM) | **World Action Model** for zero-shot cross-embodiment in-context imitation from bare-hand human videos via a shared virtual-gripper action space (EGO) & closed-loop VLM selector (JEV), with zero paired human-robot data ([arXiv:2612.09104](https://arxiv.org/abs/2612.09104) · [Project Page](https://primorlee.github.io/JEV-WAM/)). |
| [I-WAM](https://github.com/primorLee/I-WAM) | **World Action Model** for data-efficient in-context learning from single human RGB videos with explicitly supervised interaction tokens (region, state, relation) ([arXiv:2612.21000](https://arxiv.org/abs/2612.21000) · [Project Page](https://primorlee.github.io/I-WAM/)). |
| [agent-workflow-platform](https://github.com/primorLee/agent-workflow-platform) | Open-source starter stack for agent products: desktop client, control plane, workers, multi-agent workflows, admin, mobile. |
| [PRman](https://github.com/primorLee/PRman) | Codex-native, scorer-backed readiness decisions for code changes. |
| [claude-stable-egress](https://github.com/primorLee/claude-stable-egress) | Fixed-egress, self-healing proxy path for Claude on remote Windows machines, plus a deploy/diagnose agent skill. |
| [offline-progress-aligner](https://github.com/primorLee/offline-progress-aligner) | Offline human–robot progress matching from interaction tokens, with trained weights. |
| [phyco-gravity-1000](https://github.com/primorLee/phyco-gravity-1000) | 1,000 synthetic videos across four gravity levels with physics annotations. |

### Merged upstream contributions · 已合并的上游贡献

**Agents & LLM apps**
- [AutoGPT#14135](https://github.com/Significant-Gravitas/AutoGPT/pull/14135) — support explicit credential-free Ollama routes
- [browser-use#5502](https://github.com/browser-use/browser-use/pull/5502) — escape plain text in generated PDFs
- [ragflow#18547](https://github.com/infiniflow/ragflow/pull/18547), [#18666](https://github.com/infiniflow/ragflow/pull/18666) — deterministic memory prompts; preserve whitespace around message references
- [NeMo-Agent-Toolkit#2174](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2174) — reject empty optimizer search spaces
- [WrenAI#2697](https://github.com/Canner/WrenAI/pull/2697) — reject collapsed relationship joins
- [FastGPT#7552](https://github.com/labring/FastGPT/pull/7552) — preserve apostrophes in content-disposition filenames
- [Scrapegraph-ai#1131](https://github.com/ScrapeGraphAI/Scrapegraph-ai/pull/1131) — resolve markdown links from the document URL
- [SillyTavern#5950](https://github.com/SillyTavern/SillyTavern/pull/5950) — parse boolean values in env migrations

**Training & RL**
- [OpenRLHF#1314](https://github.com/OpenRLHF/OpenRLHF/pull/1314) — avoid NaNs when ICEPOP filters overflow ratios
- [AReaL#1633](https://github.com/areal-project/AReaL/pull/1633) — prevent leaks after RTensor delete failures
- [open-instruct#1844](https://github.com/allenai/open-instruct/pull/1844) — fix Olmo Hybrid weight loading in GRPO
- [ms-swift#9953](https://github.com/modelscope/ms-swift/pull/9953) — fix external plugin module name collisions
- [stable-worldmodel#320](https://github.com/galilai-group/stable-worldmodel/pull/320) — fix single-elite variance updates in CEM and iCEM

**Multimodal & generation**
- [FastVideo#1737](https://github.com/hao-ai-lab/FastVideo/pull/1737) — restore exact Qwen3-VL vision interpolation
- [DiffSynth-Studio#1628](https://github.com/modelscope/DiffSynth-Studio/pull/1628) — restore Mistral processor loading for FLUX.2
- [MiniCPM-V-CookBook#138](https://github.com/OpenSQZ/MiniCPM-V-CookBook/pull/138) — respect later-turn image placeholders in finetuning
- [InvokeAI#9521](https://github.com/invoke-ai/InvokeAI/pull/9521) — keep restored downloads restartable

**Inference & data infrastructure**
- [MNN#4789](https://github.com/alibaba/MNN/pull/4789) — buffer split Unicode tokenizer output
- [ncnn#6924](https://github.com/Tencent/ncnn/pull/6924) — stabilize logaddexp expression evaluation
- [xgboost#12484](https://github.com/dmlc/xgboost/pull/12484) — fix custom feature names for Arrow inputs
- [lancedb#3971](https://github.com/lancedb/lancedb/pull/3971) — refresh zero-lifetime OAuth tokens
