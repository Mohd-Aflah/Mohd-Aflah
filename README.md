# Mohammed Aflah

I am a software engineer in Dubai. At work I build backend systems, APIs and integrations in C#, ASP.NET Core and SQL Server. In my own time I build and measure AI systems. I hold a BTech in computer science and am studying for an MBA.

[Portfolio](https://aflah.xyz) | [All projects](https://dev.aflah.xyz/#projects) | [LinkedIn](https://www.linkedin.com/in/mohd-aflah/) | [support@aflah.xyz](mailto:support@aflah.xyz)

## Research

I co-authored a paper with six others on **brain tumor detection and segmentation**, published in the ICCSCE 2025 proceedings ([paper](https://doi.org/10.2991/978-94-6463-858-5_49), [code](https://github.com/Mohd-Aflah/BRAIN-TUMOR-DETECTION-AND-SEGMENTATION), [demo](https://mohd-aflah.github.io/BRAIN-TUMOR-DETECTION-AND-SEGMENTATION/)). It reports 96% classification accuracy with EfficientNet-B0 and 81.2% segmentation mAP with YOLOv8.

## AI projects, with measured results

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
| [Invoice Reader](https://github.com/Mohd-Aflah/invoice-reader) ([demo](https://invoice.aflah.xyz/)) | Reads receipts in the browser and checks the sums. TypeScript, React | From phone photos, 39 of 95 totals were right. When the sums agreed, 25 of 28 were |
| [ECG Arrhythmia Detector](https://github.com/Mohd-Aflah/ecg-arrhythmia-detector) ([demo](https://ecg.aflah.xyz/)) | Marks unusual heartbeats in the browser. PyTorch, JavaScript | Tested on 47,576 beats from people it never saw, with its weak spots listed |

Each README says how the numbers were made and where the project falls short.

## Apps

- [Money Manager](https://moneymanager.aflah.xyz): private personal finance that works offline
- [Science Lab](https://lab.aflah.xyz): physics and chemistry simulations in the browser
- [Weather Cast](https://weathercast.aflah.xyz): forecasts, maps and a 3D globe
- [Orbital Mechanics Simulator](https://orbits.aflah.xyz/), [Anatomy Explorer](https://anatomy.aflah.xyz/) and [Neural Network Visualizer](https://neural.aflah.xyz/): 3D in the browser

## What I work with

- **Backend:** C#, ASP.NET Core, SQL Server, Node.js, Python, FastAPI
- **AI and data:** PyTorch, TensorFlow, YOLO, scikit-learn, retrieval, model evaluation
- **Web and mobile:** React, TypeScript, Three.js, React Native, Flutter
- **Delivery:** GitHub Actions, Docker, Azure, IIS
