# AI-101 Machine Learning Assignment — Fahad Hassan

**Student:** Fahad Hassan  
**Roll No.:** 70177864  
**Program:** BS Robotics & Artificial Intelligence  
**Section:** C  
**Course:** Introduction to Artificial Intelligence (AI-101), University of Lahore

## Selected graded tasks

| Pool | Task | Problem | Dataset |
|---|---|---|---|
| A | A2 | Concrete compressive-strength regression | UCI Concrete Compressive Strength (ID 165) |
| B | B3 | E-commerce clothing review star-rating classification | Women's E-Commerce Clothing Reviews |
| C | C3 | CNN–LSTM image captioning | Flickr8k |

## Repository contents

- [A2 notebook](A2_Concrete_Strength/A2_notebook.ipynb) · [A2 data guide](A2_Concrete_Strength/data/README.md) · [A2 IEEE report source](A2_Concrete_Strength/report/source/A2_Report.tex)
- [B3 notebook](B3_Clothing_Review_Rating/B3_notebook.ipynb) · [B3 data guide](B3_Clothing_Review_Rating/data/README.md) · [B3 IEEE report source](B3_Clothing_Review_Rating/report/source/B3_Report.tex)
- [C3 notebook](C3_Image_Captioning/C3_notebook.ipynb) · [C3 data guide](C3_Image_Captioning/data/README.md) · [C3 IEEE report source](C3_Image_Captioning/report/source/C3_Report.tex)
- [Colab execution guide](COLAB_RUN_GUIDE.md)
- [AI use disclosure](AI_DISCLOSURE.md)
- [Python dependencies](requirements.txt)

## Environment and execution

Use Python 3.11. A2 downloads its UCI dataset automatically. B3 requires the Kaggle CSV upload. C3 requires Flickr8k and a GPU runtime (Google Colab T4 recommended). Open notebooks in Colab and run every cell from top to bottom. Follow each task's data README.

## Results and reports

The notebooks currently contain reproducible experiment workflows, not precomputed experiment outputs. Execute them, save the output-bearing notebooks, and populate the IEEE report sources with measured values and figures. **No metrics or findings are fabricated.** The final report PDFs must match the notebook outputs and follow the assignment's two-page, double-column limit.

## Reproducibility and integrity

- Fixed seed: 42 (where applicable).
- A2: 80/20 train/test and five-fold CV on training only.
- B3: stratified 70/15/15 split; Recommended IND excluded; train-only preprocessing and same-test ablation.
- C3: image-level 6,000/1,000/1,091 split; five captions remain grouped per image; BLEU against all five references.
- Do not commit datasets or large model/cache files. Review and understand all code before submission.

## Submission status

Repository scaffold and task workflows are committed. Final submission is **not complete** until all notebooks are executed, report PDFs are generated from actual results, the final tag is created, and repository visibility is changed to Public at submission time.
