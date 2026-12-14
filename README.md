# Andrew Chiao

**Edge AI Engineer · On-device inference, model quantization & deployment tooling**

I turn pretrained models into deployable artifacts and integrate inference runtimes on Android and embedded Linux. My work spans Qualcomm QNN/HTP, LiteRT (TensorFlow Lite), and ONNX Runtime: conversion, calibration, runtime integration, and accuracy/latency validation.

I also build developer tools for repeatable AI-assisted work: managing customized skills, planning agent roles, and handing off checked project state between coding tools.

[LinkedIn](https://www.linkedin.com/in/andrew-chiao-550717228/) · [Hugging Face](https://huggingface.co/anan19990108) · [Deployment models](https://huggingface.co/collections/anan19990108/edge-ai-deployment)

## Start here: model deployment

### [YOLOv8s 1024 INT8 — Android / QNN HTP](https://huggingface.co/anan19990108/yolov8s-1024-int8-tflite)

A full-integer TFLite export of an upstream COCO detector, with a runnable CPU example, tensor and preprocessing contracts, checksums, and an evaluation report.

- **Deployment work:** 1024×1024 export, representative-data calibration, INT8 quantization, and Android QNN HTP validation.
- **Reported result:** 6.285 ms mean model invoke on Android 13 with the QNN HTP delegate; this excludes image decoding, preprocessing, and host post-processing.
- **Evaluation boundary:** 128 calibration images came from the evaluation split. See the [model card and evaluation report](https://huggingface.co/anan19990108/yolov8s-1024-int8-tflite#validation) for accuracy results, runtime settings, and limitations.

The [Edge AI Deployment Collection](https://huggingface.co/collections/anan19990108/edge-ai-deployment) also includes Chinese text embeddings and text-line recognition exports. Each model card documents its artifacts, usage, and validation scope.

## Embedded Linux & edge systems

| Project | What it demonstrates | Where to start |
| --- | --- | --- |
| [Board Browser Kit](https://github.com/anan1999/board-browser-kit) | Firefox ESR installation and compatibility tooling for QCS8550 Linux boards, using pinned downloads and SHA-256 verification. | [Installation & verification SOP](https://github.com/anan1999/board-browser-kit/blob/main/docs/INSTALL_SOP.md) |
| [EdgeWatch AI](https://github.com/anan1999/EdgeWatch-AI) | A simulator-driven AWS incident ingestion pipeline: MQTT → IoT Core → Lambda → DynamoDB / S3, defined with CDK. Real YOLO inference is a planned next phase. | [Architecture & roadmap](https://github.com/anan1999/EdgeWatch-AI#roadmap) |

## Tools for repeatable AI-assisted development

| Project | Responsibility | Evidence / entry point |
| --- | --- | --- |
| [skillctl](https://github.com/anan1999/skillctl) | Inspect skill drift, preview updates, preserve local instructions, and restore pinned versions. | [Disposable demo & walkthrough](https://github.com/anan1999/skillctl/blob/main/docs/demo.md) |
| [agentctl](https://github.com/anan1999/agentctl) | Propose task-based roles, models, reasoning effort, and execution order; record actual outcomes. | [English quickstart](https://github.com/anan1999/agentctl/blob/main/README.en.md) |
| [Runloom](https://github.com/anan1999/runloom) | Connect agentctl and skillctl with checked task phases and handoffs between coding harnesses on one host. | [Validation & current limits](https://github.com/anan1999/runloom/blob/main/docs/VALIDATION-v0.2.md) |
| [Codex Token Lab](https://github.com/anan1999/codex-token-lab) | Compare context-management approaches using token use and task correctness on controlled fixtures. | [Measured results](https://github.com/anan1999/codex-token-lab/blob/main/RESULTS.md) |

## Applied AI projects

- [Intervu Desk](https://github.com/anan1999/intervu): a Windows bilingual interview workspace with résumé-based practice, speech transcription, and session review. [Builds & releases](https://github.com/anan1999/intervu/releases).
- [股感觀測站](https://github.com/anan1999/taiwan-stock-sentiment): local Taiwan equity sentiment and market-data research, with synthetic tests and documented data limits. Classification accuracy and predictive value remain unvalidated.

My model deployment work builds on upstream architectures and weights. My contributions focus on conversion, quantization, integration, tooling, and validation; source attribution and licenses are documented in each project.
