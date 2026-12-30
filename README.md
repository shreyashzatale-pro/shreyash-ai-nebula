# Shreyash AI — NEBULA

![Shreyash AI — NEBULA — project cover](portfolio-cover.svg)

[Developer portfolio](https://github.com/shreyashzatale-pro) · [All projects](https://github.com/shreyashzatale-pro?tab=repositories)

An original notebook-based AI assistant and experimental inference workspace for Kaggle. Built as a personal B.Tech CSE project by Shreyash Zatale with AI-assisted development.

## Source versions

| Notebook | Purpose |
|---|---|
| `notebooks/01-shreyash-ai-tpu.ipynb` | First multilingual Qwen-based chatbot with JAX TPU inference. |
| `notebooks/02-shreyash-ai-v2.ipynb` | Adaptive TPU/GPU/CPU backend and encrypted local chat profiles. |
| `notebooks/03-nebula-v3.ipynb` | NEBULA interface, focus modes, document tools and calculator. |
| `notebooks/04-nebula-extended-preview.ipynb` | Later experimental UI, online reference lookup, vision/document and image tools. |

## Run

Read the configuration and setup cells first. Import a notebook into Kaggle or another compatible Jupyter environment. Enable only the accelerator and internet access needed for your chosen model, select the model size appropriate to available memory, and run cells in order. The extended preview requires its earlier cells before the appended feature cells. It is an experimental snapshot, not a production service.

No weights, chat history, credentials, generated cell outputs, private notebook metadata or account data are included. Models must be obtained separately from their official sources under their own licenses; Qwen pretrained models and all other dependencies are not original models created by this project. API/model availability and Kaggle resource quotas vary.

## Validation and limitations

The notebook JSON and Python source syntax were checked (IPython magic lines excluded from static parsing). One misplaced indent in the extended notebook's last display cell was corrected. Prior conversation reported successful Qwen3-8B TPU inference; this publication does not independently reproduce that run. Larger models and appended experimental tools are not comprehensively validated. Do not assume every GPU, CPU or TPU configuration works. Treat generated answers and code as potentially incorrect, and do not upload confidential materials to external services.

## Copyright

See [LICENSE](LICENSE). All rights reserved for the original source and documentation only; third-party components retain their own terms.
