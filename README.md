# Earthquake and Tsunami Analysis

An exploratory study of 782 seismic events from 2001 to 2022 using pandas, Matplotlib and Seaborn.

## Setup

Use Python 3.12 in a virtual environment.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Run the analysis

Download [earthquake_data_tsunami.csv](https://github.com/Adi8642/projects/blob/06a0c97c9eb88638691d6ea4ec9885202eb3422d/earthquake_data_tsunami.csv) from the original project and place it beside `seismic_events.ipynb`. Start `jupyter lab seismic_events.ipynb` and run all cells.

## What the notebook shows

- Event counts and missing values across the supplied records.
- Yearly and monthly distributions, plus magnitude and depth ranges.
- A depth versus magnitude scatter plot and a comparison of magnitudes by tsunami flag.

The source contains selected events. Counts depend on coverage and selection criteria. Associations in this sample cannot provide an early warning or predict whether a particular earthquake will generate a tsunami.

Adapted from [the original project collection](https://github.com/Adi8642/projects/tree/06a0c97c9eb88638691d6ea4ec9885202eb3422d).

## More projects

[TenderPilot DE](https://github.com/avsaditya9686/Tenderpilot) · [Enterprise RAG Assistant](https://github.com/avsaditya9686/Enterprise-RAG-Assistant) · [StockPulse](https://github.com/avsaditya9686/StockPulse) · [LLM Chatbot with Session Memory](https://github.com/avsaditya9686/n8n-LLM-Chatbot) · [Telecom Customer Churn Prediction](https://github.com/avsaditya9686/Customer-Churn-Prediction)
