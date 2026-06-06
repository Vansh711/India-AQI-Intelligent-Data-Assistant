# India AQI Intelligent Data Assistant

A natural-language data analysis assistant built as part of the NeuralCity Applied GenAI Intern Screening Assignment.

## Overview

This project allows users to ask questions about India's Air Quality Index (AQI) data in plain English and receive:

* Data-backed answers
* Relevant statistics
* Visual charts
* A computation trace explaining how the answer was generated

The system uses Gemini 2.5 Flash for intent detection and Pandas for executing computations on the dataset.

---

## Tech Stack

* Gemini 2.5 Flash
* Pandas
* Matplotlib
* Gradio
* Google Colab

---

## Dataset

**Dataset:** India Air Quality Index (AQI) Dataset 2023–2025

**Source:** https://www.kaggle.com/datasets/saikiranudayana/india-air-quality-index-aqi-dataset-20232025

---

## Features

* Highest AQI lookup
* Lowest AQI lookup
* Average AQI calculation
* Top-N polluted cities
* City AQI comparison
* AQI trend analysis
* Out-of-scope question handling

---

## Example Questions

* Which city had the highest AQI in 2025?
* Which city had the lowest AQI in 2025?
* What was the average AQI in 2025?
* Top 10 polluted cities
* Compare Delhi and Mumbai AQI
* Show AQI trend for Delhi

---

## System Architecture

User Question
↓
Gemini 2.5 Flash
↓
Structured JSON Intent
↓
Pandas Query Engine
↓
AQI Dataset
↓
Answer + Computation Trace
↓
Chart + Gradio UI

---

## Design Choice

Instead of executing model-generated Python code, the system constrains Gemini to generate structured JSON intents. These intents are mapped to predefined Pandas operations.

This approach improves security, transparency, and reliability while reducing the risk of hallucinated results.

---

## Colab Notebook

https://colab.research.google.com/drive/1TJwiEBNqq9fSSHHGw7nsH15pW43BLwVM?usp=sharing

---

## Author

Vansh Chaudhary
