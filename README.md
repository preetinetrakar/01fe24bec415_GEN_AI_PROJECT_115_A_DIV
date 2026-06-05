RF-Vision: Generative AI-Powered Radio Signal Intelligence System



## Overview

RF-Vision is a Generative AI-powered RF signal intelligence system designed to classify radio frequency (RF) modulation schemes and automatically generate human-readable intelligence reports. The framework combines deep learning, computer vision, and natural language generation to provide an end-to-end solution for RF signal analysis.

The system utilizes synthetic RadioML-inspired RF signals, a CNN–Transformer ensemble classifier, and the BLIP vision-language model to analyze signal visualizations and generate comprehensive RF intelligence reports.

---

## Features

- Synthetic RF Signal Generation
- Support for 24 RF Modulation Types
- CNN-Based RF Signal Classification
- Transformer-Based RF Signal Classification
- Ensemble Learning for Improved Accuracy
- BLIP Vision-Language Signal Understanding
- Automated RF Intelligence Report Generation
- Multi-Panel Signal Visualization
- Interactive Gradio User Interface
- Real-Time Signal Analysis

---

## Supported Modulation Classes

- OOK
- 4ASK
- 8ASK
- BPSK
- QPSK
- 8PSK
- 16PSK
- 32PSK
- 16APSK
- 32APSK
- 64APSK
- 128APSK
- 16QAM
- 32QAM
- 64QAM
- 128QAM
- 256QAM
- AM-SSB-WC
- AM-SSB-SC
- AM-DSB-WC
- AM-DSB-SC
- FM
- GMSK
- OQPSK

**Total Classes:** 24

---

## System Architecture

```
RF Signal Input
       │
       ▼
Synthetic Signal Generator
       │
       ▼
Signal Visualization Engine
       │
       ▼
CNN + Transformer Ensemble
       │
       ▼
BLIP Vision-Language Analysis
       │
       ▼
RF Intelligence Report Generator
       │
       ▼
Final RF Intelligence Report
```

---

## Technologies Used

### Deep Learning
- PyTorch
- CNN
- Transformer

### Generative AI
- BLIP-Large Vision-Language Model
- Automated Report Generation

### RF Signal Processing
- NumPy
- SciPy
- RadioML-Inspired Signal Generation

### Visualization
- Matplotlib
- Spectrogram Analysis
- Constellation Diagrams
- Power Spectral Density

### User Interface
- Gradio

---

## Generated Visualizations

The system generates:

1. IQ Time-Domain Plot
2. Constellation Diagram
3. Power Spectral Density (PSD)
4. Spectrogram
5. Instantaneous Amplitude Plot
6. Instantaneous Phase Plot
7. Signal Statistics Dashboard

---

## Generated RF Intelligence Report

The AI-generated report includes:

- Modulation Type
- Confidence Score
- Signal Family
- SNR Analysis
- Top-5 Predictions
- Signal Description
- Applications
- Spectral Characteristics
- Bandwidth Information
- Threat Classification
- BLIP Visual Caption
- Technical Metadata

---

## Installation

Install all required dependencies:

```bash
pip install transformers torch torchvision pillow gradio numpy matplotlib scipy h5py scikit-learn accelerate einops timm requests
```

---

## Running the Project

Run the notebook in Google Colab or Jupyter Notebook.

Launch the Gradio Interface:

```python
demo.launch()
```

---

## Workflow

1. Generate RF Signal
2. Create Signal Visualization
3. Extract Signal Features
4. Classify Modulation Type
5. Analyze Visualization using BLIP
6. Generate RF Intelligence Report
7. Display Results through Gradio Dashboard

---

## Applications

- Wireless Communication Systems
- RF Signal Intelligence
- Spectrum Monitoring
- Electronic Warfare Research
- Communication Signal Classification
- AI-Assisted RF Analysis
- Educational RF Signal Visualization

---

## Future Scope

- Real-Time SDR Integration
- Live Spectrum Monitoring
- RF Anomaly Detection
- Interference Classification
- Edge AI Deployment
- Cloud-Based RF Intelligence Systems
- Advanced Multimodal Generative AI Models

---

## Project Title

**RF-Vision: Gen-AI-Based RF Signal Classification and Automated Intelligence Report Generation**

---

## Authors

Department of Electronics and Communication Engineering

Generative AI Project

RF-Vision: Signal-to-Text Generative RF Assistant

---

## License

This project is developed for academic, research, and educational purposes.
