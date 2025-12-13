#Deepfake Detection System
=========================

Graduation Project – Simple Overview

Project Idea
------------

This project focuses on **detecting deepfake content** using deep learning and optimization techniques. The system aims to classify input data as **Real** or **Fake**.

We currently completed **Audio** and **Image** deepfake detection modules. Work on **Explainability (XAI)** is ongoing, and **Video** and **Text** modules are planned.

Team Members
------------

*   Jana Ahmed
    
*   Riwan Ashraf
    
*   Rana Saad
    
*   Maysam Asser
    

Completed Modules
-----------------

*    Audio Deepfake Detection
    
*    Image Deepfake Detection
    

Ongoing / Future Modules
------------------------

*    Explainability (XAI)
    
*    Video Deepfake Detection
    
*    Text-based Deepfake Detection
    

Optimization Techniques Used
----------------------------

The following optimization algorithms were applied to improve feature extraction and model performance:

*   Ant Colony Optimization (ACO)
    
*   Particle Swarm Optimization (PSO)
    
*   Hill Climbing
    
*   Simulated Annealing
    
*   Tabu Search
    

These techniques were used in both **audio** and **image** modules.

Audio Deepfake Detection (Simple Pipeline)
==========================================

Audio Processing Steps
----------------------

1.  **Audio Input & Normalization**Ensures consistent loudness across samples.
    
2.  **Voice Activity Detection (VAD)**Removes silence and non-speech regions to focus on useful speech content.
    
3.  **Feature Extraction**
    
    *   Framing and windowing
        
    *   STFT
        
    *   Mel-Spectrogram generation
        
4.  **GAN-based Augmentation**A GAN generates realistic fake audio to strengthen the detector.
    
5.  **CNN Feature Extraction**CNN learns visual patterns from Mel-spectrograms.
    
6.  **LSTM Temporal Modeling**LSTM captures time-based speech patterns and irregularities.
    
7.  **Classification**Final output: **Real or Fake**
    

Audio Datasets
--------------

*   ASVspoof 2019
    
*   ASVspoof 2021
    
*   H-Voice
    
*   WaveFake
    
*   Fake-or-Real (FoR)
    

Image Deepfake Detection (Simple Pipeline)
==========================================

Image Processing Steps
----------------------

1.  **Data Collection**Real and fake images from large public datasets.
    
2.  **Preprocessing**
    
    *   Resize images
        
    *   Normalize pixel values
        
    *   Optional frequency and noise analysis
        
3.  **Feature Extraction**
    
    *   CNN-based deep features
        
    *   Frequency-domain features
        
    *   GAN discriminator features
        
4.  **Classification Model**CNN or Transformer-based model predicts **Real / Fake**.
    

Image Datasets
--------------

*   GenImage
    
*   ForgeryNet
    
*   DiffusionDB
    

Explainability (XAI)
--------------------

Explainability is used to understand **why** the model predicts an image or audio as fake.

*   Grad-CAM visualizations
    
*   Frequency spectrum analysis
    
*   Residual and heatmap inspection
    

Evaluation Metrics
------------------

*   Accuracy
    
*   Precision
    
*   Recall
    
*   F1-score
    
*   ROC-AUC
    

Deployment
----------

Models can be exported using:

*   ONNX
    
*   TorchScript
    
*   TensorFlow Lite
    

Future Work
-----------

*   Video Deepfake Detection
    
*   Text-based Deepfake Detection
    
*   Multimodal Deepfake Detection System
    

> This repository is part of our graduation project focused on building a robust and explainable deepfake detection system.
