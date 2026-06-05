RF-Vision: Generative AI-Powered Radio Signal Intelligence System


Overview

RF-Vision is a Generative AI-powered RF signal intelligence system designed to classify radio frequency modulation schemes and automatically generate human-readable intelligence reports. The framework combines deep learning, computer vision, and natural language generation to provide an end-to-end solution for RF signal analysis.

The system uses synthetic RadioML-inspired RF signals, a CNN–Transformer ensemble classifier, and the BLIP vision-language model to analyze signal visualizations and generate detailed RF intelligence reports.

Key Features

✅ Synthetic RF Signal Generation

✅ Support for 24 Modulation Types

✅ CNN-Based RF Signal Classification

✅ Transformer-Based RF Signal Classification

✅ Ensemble Learning for Improved Accuracy

✅ BLIP Vision-Language Signal Understanding

✅ Automated RF Intelligence Report Generation

✅ Signal Visualization Dashboard

✅ Interactive Gradio User Interface

✅ Real-Time Signal Analysis

Supported Modulation Classes
OOK
4ASK
8ASK
BPSK
QPSK
8PSK
16PSK
32PSK
16APSK
32APSK
64APSK
128APSK
16QAM
32QAM
64QAM
128QAM
256QAM
AM-SSB-WC
AM-SSB-SC
AM-DSB-WC
AM-DSB-SC
FM
GMSK
OQPSK

Total Classes: 24

System Architecture

RF Signal Input
↓
Synthetic Signal Generator
↓
Signal Visualization Engine
↓
CNN + Transformer Ensemble Classifier
↓
BLIP Vision-Language Analysis
↓
RF Intelligence Report Generator
↓
Final Output Report

Technologies Used
Deep Learning
PyTorch
CNN
Transformer
Generative AI
BLIP-Large Vision Language Model
Natural Language Report Generation
RF Signal Processing
NumPy
SciPy
RadioML-inspired Signal Generation
Visualization
Matplotlib
Signal Spectrograms
Constellation Diagrams
Power Spectral Density
User Interface
Gradio
Generated Visualizations

The system generates:

IQ Time Domain Plot
Constellation Diagram
Power Spectral Density (PSD)
Spectrogram
Instantaneous Amplitude Analysis
Instantaneous Phase Analysis
Signal Statistics Dashboard
Generated Intelligence Report

The AI-generated report includes:

Predicted Modulation Type
Classification Confidence
Signal Family
SNR Analysis
Top-5 Predictions
Modulation Description
Applications
Spectral Characteristics
Bandwidth Information
Threat Classification
BLIP Visual Caption
Technical Metadata
Installation

Install required dependencies:

pip install transformers torch torchvision pillow gradio numpy matplotlib scipy h5py scikit-learn accelerate einops timm requests
Running the Project

Run the notebook in Google Colab or Jupyter Notebook:

python app.py

or launch the Gradio interface:

demo.launch()
Project Workflow
Generate RF Signal
Create Signal Visualization
Extract RF Features
Classify Modulation Type
Analyze Visualization using BLIP
Generate Intelligence Report
Display Results in Gradio Dashboard
Applications
Wireless Communication Systems
RF Signal Intelligence
Spectrum Monitoring
Electronic Warfare Research
Communication Signal Classification
Signal Analysis Education
AI-Assisted RF Monitoring
Future Scope
Real-time SDR Integration
Live Spectrum Monitoring
RF Anomaly Detection
Interference Classification
Edge AI Deployment
Cloud-Based RF Intelligence Platform
Advanced Multimodal Foundation Models
