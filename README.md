# Andrew Chiao

**Edge AI Engineer | Qualcomm QNN · LiteRT · ONNX Runtime**

I deploy and optimize AI models on edge devices, with a focus on hardware-accelerated inference, model quantization, and SDK development across Android and Linux.

My work connects model conversion and calibration with runtime integration, reusable APIs, and device-level accuracy and latency validation.

[LinkedIn](https://www.linkedin.com/in/andrew-chiao-550717228/) · [Hugging Face](https://huggingface.co/anan19990108) · [Edge AI Model Collection](https://huggingface.co/collections/anan19990108/edge-ai-deployment)

## Focus

- **On-device inference:** Qualcomm QNN/HTP, LiteRT (TensorFlow Lite), and ONNX Runtime.
- **Model optimization:** conversion, quantization, calibration, and accuracy/performance trade-offs.
- **Runtime & SDK integration:** Android and embedded Linux inference pipelines, lifecycle management, and consistent APIs.
- **Reproducible validation:** documented model contracts, preprocessing, target hardware, and measurement boundaries.

## Selected edge AI work

### [YOLOv8s 1024 INT8 — Qualcomm QNN HTP](https://huggingface.co/anan19990108/yolov8s-1024-int8-tflite)

A deployment case covering model export, representative-data calibration, full-integer quantization, Android integration, and device-level validation. The model card documents accuracy and latency results with their measurement conditions.

### [Edge AI Deployment Collection](https://huggingface.co/collections/anan19990108/edge-ai-deployment)

Downloadable deployment models spanning object detection, embeddings, and OCR. See each model card for artifact details, usage, validation status, and limitations.

### [Board Browser Kit](https://github.com/anan1999/board-browser-kit)

An independent Firefox ESR installation and compatibility tool for QCS8550 Linux boards, with pinned package downloads, SHA-256 verification, and installation documentation.

## Developer tools

| Project | Purpose |
| --- | --- |
| [skillctl](https://github.com/anan1999/skillctl) | On-demand AI skill management with update previews, local-change preservation, and portable version snapshots. |
| [Codex Token Lab](https://github.com/anan1999/codex-token-lab) | Reproducible experiments that measure context use and task correctness, with documented results and limitations. |

The linked models build on upstream architectures and weights. My contributions focus on conversion, quantization, deployment integration, tooling, and validation, as described in each project.
