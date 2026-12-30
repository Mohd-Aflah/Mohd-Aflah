# Mohammed Aflah

I am a software engineer in Dubai. At work I build backend systems, APIs and integrations in C#, ASP.NET Core and SQL Server. In my own time I build and measure AI systems. I hold a BTech in computer science and am studying for an MBA.

[Portfolio](https://aflah.xyz) | [All projects](https://dev.aflah.xyz/#projects) | [LinkedIn](https://www.linkedin.com/in/mohd-aflah/) | [support@aflah.xyz](mailto:support@aflah.xyz)

## Research

I co-authored a paper with six others on **brain tumor detection and segmentation**, published in the ICCSCE 2025 proceedings ([paper](https://doi.org/10.2991/978-94-6463-858-5_49), [code](https://github.com/Mohd-Aflah/BRAIN-TUMOR-DETECTION-AND-SEGMENTATION), [demo](https://mohd-aflah.github.io/BRAIN-TUMOR-DETECTION-AND-SEGMENTATION/)). It reports 96% classification accuracy with EfficientNet-B0 and 81.2% segmentation mAP with YOLOv8.

## AI products

| Product | What it does | What I measured |
|---|---|---|
| **[ClauseGrid](https://clausegrid.aflah.xyz)** ([showcase](https://github.com/Mohd-Aflah/ClauseGrid-Showcase)) | RAG over AI, data and security laws. Every answer stands beside its clause. Python, LightGBM, TypeScript | On 99 test questions it answered 88% of those the laws cover and refused 96% of those they do not |
| **[Loadline](https://loadline.aflah.xyz)** ([showcase](https://github.com/Mohd-Aflah/Loadline-Showcase)) | MLOps: forecasts Britain's electricity demand daily and retrains, tests and replaces its own model. Python, TypeScript | Error of 3.21% over 358 replayed days of 2026. The grid operator had 3.00%, "same time last week" 8.28% |
| **[Headgate](https://headgate.aflah.xyz)** ([showcase](https://github.com/Mohd-Aflah/Headgate-Showcase)) | A gate in front of language models: policies, attack detection, budgets, evaluation, governance. Python, TypeScript | The detector stopped 86.3% of 967 unseen attacks and 0.7% of 1,679 harmless texts |
| **[Stainwise](https://stainwise.aflah.xyz)** ([showcase](https://github.com/Mohd-Aflah/Stainwise-Showcase)) | Names the tissue in colon cancer sections, in the browser. Research only. PyTorch, ONNX, TypeScript | 88.5% on new patients of its first clinic, where colours alone reach 22%. On older scans 74%. The 97% on many hospitals proves less: colours alone reach 77% there |
| **[Ledgerhand](https://ledgerhand.aflah.xyz)** ([showcase](https://github.com/Mohd-Aflah/Ledgerhand-Showcase)) | An agent that reads, checks and proposes on supplier invoices. A person signs. TypeScript | 45 of 48 invoices decided right for the right reason, 0 of 32 wrong payments |

The code of these five is private. Each site has its full documentation and a research paper, including where the product falls short.

## Open-source AI projects

| Project | What it does | What I measured |
|---|---|---|
| [Safe Business Agent](https://github.com/Mohd-Aflah/safe-business-agent) ([demo](https://agent.aflah.xyz/)) | A refund agent held to hard limits. C#, ASP.NET Core, React | 0 of 400 generated attacks got past the limits (0% to 0.95%). It also wrongly blocked 60 of 200 honest visits |
| [RAG with Proof](https://github.com/Mohd-Aflah/rag-with-proof) ([demo](https://rag.aflah.xyz/)) | Answers from documents with the exact quote, or refuses. JavaScript | Right 83% of the time when it answers. Refuses 91% of questions that have no answer (600 questions) |
| [MLOps Pipeline](https://github.com/Mohd-Aflah/mlops-pipeline) ([demo](https://mlops.aflah.xyz/)) | Trains, tests, releases, watches and rolls back a model. Python, FastAPI, Docker, React | On a year of real bike rentals, a model left alone missed by 32.8%, and one retrained every four weeks by 17.3% |
| [LLM Gateway](https://github.com/Mohd-Aflah/llm-gateway) ([demo](https://gateway.aflah.xyz/)) | One API to several AI models, with budgets. C#, ASP.NET Core, React | 0 of 300 bursts of traffic overspent the budget. It adds 0.24 ms to a typical call |
| [AI Security Scanner](https://github.com/Mohd-Aflah/ai-security-scanner) ([demo](https://scanner.aflah.xyz/)) | Attacks a chatbot in controlled tests. Python, React | Telling a model to keep a secret did not help: it leaked in 55 of 60 tries. Keeping it out of the prompt did |
| [LLM Test Bench](https://github.com/Mohd-Aflah/llm-test-bench) ([demo](https://testbench.aflah.xyz/)) | Tells a real difference between models from luck. Python, React | A longer prompt made a model worse: 23 of 40 tasks passed, down from 34 |
| [Demand Forecasting](https://github.com/Mohd-Aflah/demand-price-forecasting) ([demo](https://forecast.aflah.xyz/)) | Shop demand, and what a better forecast is worth. Python, scikit-learn, React | Error of 50.6% against 52.9% for the best simple rule, over 29,776 forecasts |
| [AI Governance Desk](https://github.com/Mohd-Aflah/ai-governance-desk) ([demo](https://governance.aflah.xyz/)) | Sorts AI systems by EU AI Act risk. C#, ASP.NET Core, React | Agrees with 68 of 68 worked cases. No lawyer has reviewed it |
| [Research Assistant](https://github.com/Mohd-Aflah/research-assistant-multi-agent) ([demo](https://research.aflah.xyz/)) | Several agents research at once, one writes. A program checks each figure against its source. JavaScript, with a free model on your own computer or the Claude API | Not measured on real topics yet. The check finds all three mistakes planted in its example |
| [ECG Arrhythmia Detector](https://github.com/Mohd-Aflah/ecg-arrhythmia-detector) ([demo](https://ecg.aflah.xyz/)) | Marks unusual heartbeats in the browser. PyTorch, JavaScript | Tested on 47,576 beats from people it never saw, with its weak spots listed |

Each project has a short research paper in `docs/PAPER.md`: question, method, data, results, failures and references. Everything runs on your own computer without a paid service.

## 3D and science

- [3D Anatomy Explorer](https://anatomy.aflah.xyz) ([code](https://github.com/Mohd-Aflah/anatomy-explorer-3d)): take a human body apart and cut it open
- [3D Molecule Viewer](https://molecules.aflah.xyz) ([code](https://github.com/Mohd-Aflah/molecule-viewer-3d)): find, measure and compare compounds, checked against PubChem
- [Neural Network Visualizer](https://neural.aflah.xyz) ([code](https://github.com/Mohd-Aflah/neural-network-visualizer-3d)): train a real network and watch it learn
- [Orbital Mechanics Simulator](https://orbits.aflah.xyz) ([code](https://github.com/Mohd-Aflah/orbital-mechanics-simulator)): plan trips between the planets on their real orbits
- [Sign Language to Text](https://signs.aflah.xyz) ([code](https://github.com/Mohd-Aflah/sign-language-to-text)): the fingerspelling alphabet, read from your camera

## Apps

- [Money Manager](https://moneymanager.aflah.xyz): private personal finance that works offline
- [Science Lab](https://lab.aflah.xyz): physics and chemistry simulations in the browser
- [Weather Cast](https://weathercast.aflah.xyz): forecasts, maps and a 3D globe

## What I work with

- **Backend:** C#, ASP.NET Core, SQL Server, Node.js, Python, FastAPI
- **AI and data:** PyTorch, TensorFlow, YOLO, scikit-learn, LightGBM, ONNX, RAG, agents, MLOps, model evaluation
- **Web and mobile:** React, TypeScript, Three.js, React Native, Flutter
- **Delivery:** GitHub Actions, Docker, Azure, IIS
