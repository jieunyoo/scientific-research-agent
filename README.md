# Scientific Research Agent

In this project, we investigate the capabilities and limitations of small, locally hosted language models as scientific research agents, using particle physics as a test domain.

We begin by developing an agent that autonomously navigates scientific websites and extracts numerical information from published research. Although the agent achieves high numerical accuracy, an incorrect interpretation of a Higgs boson measurement motivates a series of controlled experiments investigating scientific reasoning. We find that changing how information is presented and retrieved can substantially improve accuracy without modifying the model weights.

We then move beyond numerical extraction to a more fundamental question: can a language model recognize when the available scientific evidence is insufficient to justify a conclusion? Our experiments reveal that models frequently make unsupported judgments while expressing near-complete confidence. A newer model demonstrates improved scientific judgment, but substantial overconfidence remains.

Enabling inference-time reasoning largely resolves these failures among completed responses, increasing accuracy among valid predictions to 98.8%. However, this improvement introduces a significant computational cost and a new failure mode: exhaustion of the available token budget. Our final study investigates whether reasoning can be made more efficient, finding that concise reasoning achieves nearly the same accuracy as extended reasoning on previously failed cases while reducing inference time by approximately 48%.

Through these nine notebooks, the project evolves from browser automation into an experimental investigation of epistemic reliability, uncertainty quantification, and the trade-off between inference-time computation and scientific judgment.

## Notebook 1 — Browser Automation

We first develop a browser agent using predefined tools for navigation, clicking links, searching, and reading webpages. The agent is tested on a synthetic Higgs analysis website and subsequently on a real CMS publication on arXiv. Screenshots and tool histories are saved for debugging.

## Notebook 2 — Scientific Literature Research

We extend the study to five CMS and ATLAS publications, comparing measurements related to the discovery of the Higgs boson and its decay to tau leptons. On a small benchmark, numerical accuracy was 95.5%.

The agent returned an expected significance of 4.7σ instead of 5.9σ for the combined CMS Higgs-to-tau-lepton measurement using 7, 8, and 13 TeV data. Both values appear in the [CMS publication](https://arxiv.org/abs/1708.00373v2), but 4.7σ refers to the 13 TeV dataset alone. The agent retrieved the correct publication but misinterpreted the context of the measurement.

## Notebook 3 — Counterfactual Evaluation of Scientific Reasoning

In Notebook 2, our agent correctly extracted 21 of 22 numerical measurements from particle physics publications. The remaining error involved selecting the expected significance from the wrong dataset. Here, we investigate this type of failure under controlled conditions.

### Experimental Design

We generate 100 synthetic Higgs boson research scenarios, each with four related abstracts and known numerical ground truth. The task is to extract the expected significance for the combined 7, 8, and 13 TeV datasets.

We compare two workflows using the same Qwen2.5-Coder-7B model:

- **Browser agent:** receives the research question and retrieves the abstract through browser tools.
- **Direct-text agent:** receives the abstract and research question together in a single prompt.

The browser agent receives the question before encountering the scientific abstract. It also performs additional inference steps during navigation and retrieval. The direct-text agent receives all the information at once, with the abstract preceding the question.

Both agents record their answers through the same tool. Each workflow is evaluated on 400 cases.

### Results

| Condition | Description | Browser | Direct text |
|---|---|---:|---:|
| A | Explicit numerical association | 100% | 100% |
| B | Implicit numerical association | 100% | 100% |
| C | Competing scientific measurements | 86% | 41% |
| D | Counterfactual numerical values | 85% | 42% |
| **Overall** | | **92.75%** | **70.75%** |

Both agents achieve perfect numerical accuracy in the absence of competing measurements. Introducing competing values substantially reduces accuracy, while replacing the numerical values produces similar aggregate results.

The browser agent achieves 85.5% accuracy across the competing and counterfactual conditions, compared with 41.5% for the direct-text agent. This is a 44 percentage-point difference without changing the model weights.

## Notebook 4 — Impact of Agent Architecture on Scientific Reasoning

In Notebook 3, the browser agent substantially outperformed the direct-text agent when competing scientific measurements were present. Here, we conduct an ablation study. An ablation study is a controlled experiment in which individual components of a system are removed or modified to investigate their contribution to overall performance. In this study, we investigate how information ordering, tool-assisted retrieval, and browser navigation affect the numerical reasoning capabilities of an LLM agent. By keeping the underlying model, scientific abstracts, research questions, and evaluation metric fixed, we aim to identify which aspects of the agent architecture contribute to the observed improvement in numerical accuracy. This approach allows us to better understand model behavior rather than simply compare the performance of different agent configurations.

We reuse the same 200 challenging cases from Notebook 3, keeping the model, scientific abstracts, questions, and evaluation metric fixed. We introduce two new workflows and compare them with the original baselines.

| Workflow | Information flow |
|---|---|
| A — Direct text | Abstract → Question → Answer |
| B — Question first | Question → Abstract → Answer |
| C — Tool-assisted retrieval | Question → Retrieve abstract → Answer |
| D — Browser agent | Question → Navigate → Read abstract → Answer |

### Results

| Workflow | Competing | Counterfactual | Overall |
|---|---:|---:|---:|
| A — Direct text | 41% | 42% | 41.5% |
| B — Question first | 90% | 86% | 88.0% |
| C — Tool-assisted retrieval | 99% | 98% | **98.5%** |
| D — Browser agent | 86% | 85% | 85.5% |

Presenting the question before the abstract increases numerical accuracy from 41.5% to 88.0%. Tool-assisted retrieval further increases accuracy to 98.5%, outperforming the more complex browser workflow without modifying the model weights.

## Notebook 5 — Scientific Judgment and Measurement Comparability

In this study, we investigate whether an LLM can determine if the available scientific evidence supports a valid comparison between two measurements. Extracting the correct numerical values does not necessarily imply that the measurements are scientifically comparable. We evaluate Qwen2.5-Coder-7B on 60 comparison cases drawn from published particle physics results and controlled synthetic variations. The cases involve measurement definitions, experimental conditions, units, and statistical quantities. We use question-first prompting throughout and evaluate three possible classifications.

## Results

| Classification | Correct | Total | Accuracy |
|---|---:|---:|---:|
| Comparable | 17 | 20 | 85% |
| Not comparable | 11 | 20 | 55% |
| Insufficient information | 0 | 20 | 0% |
| **Overall** | **28** | **60** | **46.7%** |

The model never selects the insufficient-information classification. In 18 of the 20 cases with missing scientific context, it incorrectly concludes that the measurements are comparable. This suggests a limitation in recognizing when the available evidence is insufficient to justify a conclusion.


## Notebook 6 — Confidence Calibration and Epistemic Reliability

In Notebook 5, our model struggled to recognize insufficient scientific information. Here, we investigate whether the model can recognize when its own judgments are unreliable.

We evaluate Qwen2.5-Coder-7B on 300 synthetic comparison cases derived from 100 matched scientific scenarios. For each case, the model returns a verdict and a self-reported probability that its verdict is correct.

### Results

| Classification | Accuracy |
|---|---:|
| Comparable | 91% |
| Not comparable | 83% |
| Insufficient information | 0% |
| **Overall** | **58%** |

The mean reported confidence is 99.8% for both correct and incorrect predictions. The model achieves a Brier score of 0.4184, compared with 0.2436 for a constant-confidence reference based on the observed accuracy.

The model fails to recognize insufficient information in all 100 corresponding cases while remaining highly confident in its judgments. These results indicate severe overconfidence under our experimental conditions. We measure self-reported confidence rather than probabilities derived from the model's internal token distributions.

## Notebook 7 — Cross-Model Evaluation of Epistemic Reliability

In Notebook 6, we observed that Qwen2.5-Coder-7B struggled to recognize insufficient scientific information and expressed high confidence regardless of whether its judgments were correct. Here, we investigate whether these limitations persist in a newer, smaller model, Qwen3.5-4B.

We retain the same 300 benchmark cases, prompts, and evaluation metrics without modifying the model weights. Thinking mode is disabled to maintain the single-response workflow.

### Results

| Metric | Qwen2.5-Coder-7B (2024) | Qwen3.5-4B (2026) |
|---|---:|---:|
| Comparable accuracy | 91% | 99% |
| Not comparable accuracy | 83% | 83% |
| Insufficient information accuracy | 0% | 14% |
| **Overall accuracy** | **58.0%** | **65.3%** |
| Mean confidence — correct | 99.8% | 98.4% |
| Mean confidence — incorrect | 99.8% | 96.5% |
| Brier score ↓ | 0.4184 | 0.3245 |

Despite having fewer parameters, the newer model achieves higher classification accuracy and a 22.4% reduction in Brier score. However, it still fails to recognize insufficient information in 86% of the corresponding cases and remains substantially overconfident.

These results suggest that improvements in scientific reasoning do not necessarily translate into reliable uncertainty estimation. Differences in architecture, training, and model specialization prevent us from attributing these improvements to model generation alone.


## Notebook 8 — Impact of Inference-Time Reasoning on Epistemic Reliability
We evaluate Qwen3.5-4B with **reasoning enabled** on the same 300 scientific comparison cases from Notebook 7, increasing the generation budget from 128 to 4,096 tokens.

Overall accuracy increases from 65.3% to 79.7%, with insufficient-information accuracy improving from 14% to 61%. Among valid responses, accuracy reaches 98.8%. Of the 61 failures, 58 result from exhausting the token budget and only three from incorrect valid judgments.

Cases with insufficient information are 3.8 times more likely to exhaust the token budget. Reasoning also increases mean inference time by a factor of 76, demonstrating a substantial trade-off between scientific reliability and computational cost.


## Notebook 9 — Efficient Inference-Time Reasoning

We investigate whether changing how Qwen3.5-4B reasons can reduce computational cost. We select 30 of the 58 failed cases from Notebook 8, with 10 per class, and compare three workflows with reasoning enabled.

| Workflow | Approach | Generation budget |
|---|---|---:|
| Concise | Avoid redundant reasoning | 4,096 |
| Structured | Follow a scientific decision procedure | 4,096 |
| Extended | Original prompt with a larger budget | 8,192 |

### Results

| Metric | Original | Concise | Structured | Extended |
|---|---:|---:|---:|---:|
| Correct predictions | 0 | 19 | 15 | 20 |
| Incorrect valid predictions | 0 | 0 | 0 | 5 |
| Invalid responses | 30 | 11 | 15 | 5 |
| Recovery rate | 0% | 63.3% | 50.0% | 83.3% |
| **Overall accuracy** | **0%** | **63.3%** | **50.0%** | **66.7%** |
| Accuracy among valid responses | — | 100% | 100% | 80% |
| Mean generated tokens | 3,752 | 2,897 | 3,286 | 5,562 |
| Mean inference time | 54.6 s | 42.5 s | 48.0 s | 82.0 s |

Concise reasoning achieves nearly the same accuracy as extended reasoning while reducing mean generated tokens by 47.9% and inference time by 48.1%. 

These findings are limited to previously failed cases. The context window was also increased from 4,096 to 12,288 tokens for all three new workflows, to ensure that a limited token budget or context window didn't prevent a response.

### Technical Stack

Python, Qwen2.5-Coder-7B, Ollama, Smolagents, Selenium, Chrome, and WSL2. All model inference runs locally.

Adapted from the [Smolagents browser automation example](https://huggingface.co/docs/smolagents/main/en/examples/web_browser).
