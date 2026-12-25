# Scientific Research Agent

In this project, we investigate whether a small, locally hosted language model can autonomously navigate scientific websites and extract numerical information from particle physics publications.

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


## Technical Stack

Python, Qwen2.5-Coder-7B, Ollama, Smolagents, Selenium, Chrome, and WSL2. All model inference runs locally.

Adapted from the [Smolagents browser automation example](https://huggingface.co/docs/smolagents/main/en/examples/web_browser).
