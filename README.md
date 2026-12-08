# AI-101 Machine Learning Assignment — Fahad Hassan

**Student:** Fahad Hassan  
**Roll No.:** 70177864  
**Program:** BS Robotics & Artificial Intelligence  
**Section:** C

This repository contains three distinct machine-learning tasks:

| Task | Problem | Dataset | Main approach |
|---|---|---|---|
| A2 | Concrete compressive-strength prediction | UCI Concrete Compressive Strength | Regression |
| B3 | Clothing review rating prediction | Women's E-Commerce Clothing Reviews | NLP + classification |
| C3 | Image caption generation | Flickr8k | CNN encoder + LSTM decoder |

## Repository structure
- `A2_Concrete_Strength/` — regression notebook and report source
- `B3_Clothing_Review_Rating/` — text/classification notebook and report source
- `C3_Image_Captioning/` — image-captioning notebook and report source
- `requirements.txt` — Python dependencies
- `AI_DISCLOSURE.md` — AI-use disclosure

## Environment
Python 3.11 is recommended. In Google Colab, open each notebook and run cells from top to bottom. Notebooks are designed to save plots and metrics under each task's `outputs/` directory.

## Dataset setup
- **A2:** The notebook retrieves the UCI Concrete Compressive Strength dataset using `ucimlrepo`.
- **B3:** Download the Women's E-Commerce Clothing Reviews CSV from Kaggle and upload it when prompted. Do not commit the dataset.
- **C3:** Download Flickr8k images and captions from a permitted source, upload/extract them in Colab, then set the paths requested in the notebook.

## Reproducibility and academic integrity
All reported results must come from executing the notebooks. No metric values are pre-filled or fabricated. Keep train/validation/test data separate, fit preprocessing only on training data, and document any deviations from the assignment brief. Review the report source after execution and insert the measured values and generated figures.

## Student
Fahad Hassan — 70177864
