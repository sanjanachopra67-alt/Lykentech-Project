# Lykentech-Project
## AI-Driven Chiller Optimization for HVAC Systems

## Overview

This project focuses on the application of **Machine Learning (ML)** and **Artificial Intelligence (AI)** to optimize the operation of water-cooled chiller plants used in commercial HVAC systems. Developed as part of an internship at **Lykentech**, a company specializing in **Building Management Systems (BMS)** for HVAC automation, the project aims to improve energy efficiency, reduce operational costs, and enable intelligent control of chiller systems.

The repository contains research, data processing pipelines, machine learning models, optimization strategies, and implementation code for predicting cooling demand, estimating energy consumption, detecting equipment faults, and optimizing chiller operation.

## Objectives

* Develop data-driven models for HVAC chiller optimization.
* Predict cooling load using historical operating and weather data.
* Estimate chiller power consumption and system efficiency.
* Detect anomalies and potential equipment faults.
* Optimize chiller sequencing and operating parameters.
* Integrate machine learning with traditional HVAC control strategies.
* Provide a scalable framework for AI-enabled Building Management Systems.

## Features

* Historical HVAC data preprocessing and feature engineering
* Cooling load forecasting using XGBoost
* Energy consumption prediction using LightGBM and Random Forest
* Fault detection using PCA and Autoencoders
* Machine Learning-augmented Model Predictive Control (MPC)
* Reinforcement Learning-based control strategies (SAC/PPO/DDPG)
* Physics-informed validation for model reliability
* Performance evaluation using industry-standard metrics
* Modular Python implementation for easy experimentation

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* LightGBM
* TensorFlow / PyTorch
* Matplotlib
* Jupyter Notebook

## Project Structure

```text
├── data/                  # Raw and processed datasets
├── notebooks/             # Research and experimentation notebooks
├── preprocessing/         # Data cleaning and feature engineering
├── models/                # ML model implementations
├── optimization/          # MPC and RL algorithms
├── evaluation/            # Performance metrics and analysis
├── reports/               # Documentation and research material
├── figures/               # Plots and diagrams
└── README.md
```

## Machine Learning Pipeline

1. Data Collection from HVAC/BMS systems
2. Data Cleaning and Feature Engineering
3. Cooling Load Forecasting
4. Energy Consumption Prediction
5. Fault Detection
6. Chiller Optimization
7. Model Evaluation
8. Deployment within a Building Management System

## Applications

* Commercial Buildings
* Hospitals
* Office Complexes
* Shopping Malls
* Industrial Facilities
* Smart Buildings
* Data Centers

## Future Work

* Real-time integration with BMS platforms
* Digital Twin implementation
* Explainable AI (XAI) for decision transparency
* Edge AI deployment on industrial controllers
* Multi-chiller optimization
* Predictive maintenance using streaming sensor data

## Acknowledgements

This project was developed during an internship at **Lykentech**, focusing on the integration of Artificial Intelligence into Building Management Systems for HVAC applications. The work combines academic research with practical industry applications to explore intelligent, energy-efficient control strategies for modern chiller plants.
