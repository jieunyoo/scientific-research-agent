# Scientific Research Agent

In this project, we investigate whether a small, locally hosted language model can autonomously navigate scientific websites and extract numerical information from particle physics publications.

## Notebook 1 — Browser Automation

We first develop a browser agent using predefined tools for navigation, clicking links, searching, and reading webpages. The agent is tested on a synthetic Higgs analysis website and subsequently on a real CMS publication on arXiv. Screenshots and tool histories are saved for debugging.

## Notebook 2 — Scientific Literature Research

We extend the study to five CMS and ATLAS publications, comparing measurements related to the discovery of the Higgs boson and its decay to tau leptons. On a small benchmark, numerical accuracy was 95.5%

### Failure Case

The agent returned an expected significance of 4.7σ instead of 5.9σ for the combined CMS Higgs-to-tau-lepton measurement using 7, 8, and 13 TeV data. Both values appear in the [CMS publication](https://arxiv.org/abs/1708.00373v2), but 4.7σ refers to the 13 TeV dataset alone. The agent retrieved the correct publication but misinterpreted the context of the measurement.

## Technical Stack

Python, Qwen2.5-Coder-7B, Ollama, Smolagents, Selenium, Chrome, and WSL2. All model inference runs locally.

Adapted from the [Smolagents browser automation example](https://huggingface.co/docs/smolagents/main/en/examples/web_browser).
