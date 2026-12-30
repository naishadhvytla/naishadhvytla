<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Naishadh Vytla, AI/ML Engineer and Applied AI Researcher. Chart of the smallest calibration error a test can detect: about 0.15 for one small-benchmark experiment, 0.04 for a pooled test, 0.01 on the NTU RGB+D 60 test set.">
</picture>

I train vision and language models and test whether their confidence can be trusted. I'm a final-year ECE student at KL University, India, and an AI Engineer Trainee at Calibo AI Academy.

**Open to AI/ML engineering and research roles. Graduating 2027.**

[Portfolio](https://naishadh.tech) · [Résumé](https://naishadh.tech/assets/Naishadh_Vytla_Resume.pdf) · [LinkedIn](https://www.linkedin.com/in/naishadhvytla) · [ORCID](https://orcid.org/0009-0006-0188-2166) · [Email](mailto:vytlanaishadh2@gmail.com)

## Featured work

### [When Is Calibration Measurable?](https://github.com/naishadhvytla/har3d-calibration)
First author, published in IEEE Access · [Paper](https://doi.org/10.1109/ACCESS.2026.3766037) · [Code](https://github.com/naishadhvytla/har3d-calibration)

On small skeleton action-recognition benchmarks, most reported calibration error can't be told apart from measurement noise. Of 240 experiments, only 14 could be distinguished from a perfectly calibrated model.

`PyTorch` `ST-GCN` `2s-AGCN` `CTR-GCN`

### [BTFuseViT](https://github.com/naishadhvytla/BTFuseViT_Research)
Brain tumor MRI classification, under review at BMC Medical Imaging · [Code](https://github.com/naishadhvytla/BTFuseViT_Research)

A duplicate audit found that 73.7% of a popular benchmark's test images had a copy or close relative in the training data. With those training images removed, a single Vision Transformer reaches 95.19% accuracy with 1.13% calibration error. These are benchmark results, not clinical evidence.

`PyTorch` `ViT-B/16` `Grad-CAM++`

### [Triage](https://github.com/naishadhvytla/Triage---Credit-PreScreening-Engine)
Credit pre-screening that never approves a loan by itself · [Live app](https://triagecreditscreener.netlify.app) · [Code](https://github.com/naishadhvytla/Triage---Credit-PreScreening-Engine)

It declines an application only when the model is at least 90% confident, and sends the rest to an analyst. On 2,400 held-out applications it auto-declined 14.7%, and 3.1% of those were people the bank had approved.

`scikit-learn` `JavaScript` `Supabase`

## More projects

| Project | What it does | Built with |
|---|---|---|
| [Clarity](https://clarityeda.netlify.app) | Cleans and analyzes a dataset in the browser, then writes a plain-English report | JavaScript, Supabase |
| [Document QA](https://github.com/naishadhvytla/Document_QA_App) | Answers questions about PDF and Word files, fully offline | LangChain, FAISS, LLaMA 3, Streamlit |
| [Resume Screener](https://github.com/naishadhvytla/Resume_Screener) | Ranks resumes against a job description with a local LLM | LLaMA 3, Ollama, Streamlit |

## Research

| Paper | Venue | Status |
|---|---|---|
| [When Is Calibration Measurable?](https://naishadh.tech/research/calibration/) | IEEE Access | Published |
| [BTFuseViT: brain tumor classification](https://naishadh.tech/research/btfusevit/) | BMC Medical Imaging | Under review |
| [Lung histopathology under dataset shift](https://naishadh.tech/research/lung-histopathology/) | Discover Applied Sciences | Under review |
| [HGRL-ATN: UAV navigation under GPS spoofing](https://naishadh.tech/research/hgrl-atn/) | Scientific Reports | Under review |

## Toolbox

- **Models:** PyTorch, Vision Transformers, ST-GCN, scikit-learn
- **LLM apps:** LangChain, FAISS, LLaMA 3, Streamlit
- **Evaluation:** ECE, Brier score, NLL, bootstrap confidence intervals

Finalist, VISA 24Hrs AI Hackathon, IIT Madras (2026). I speak English, Telugu and Japanese.
