# Can Accelerometer Spectra Separate Walking from Stairs?

ECE 5415 – Applied DSP & Communications, Cornell Tech, Fall 2026. Jerry Lee.

This notebook compares time-domain, frequency-domain, and combined features for walking activity classification using random forests. AI has been used to help out throughout this project including assistance with Python code refining, debugging, making sure DSP implementation was used correctly, visualization, interpretation of experimental results, and also technical documentation. Jerry was able to apply what the AI was able to analyze through the code and apply his best understanding of the data analysis in the paper.

## Run the experiment

1. Use Python 3 (the original notebook used Python 3.13.7). Install dependencies: `python -m pip install -r requirements.txt`.
2. Obtain the original ZIP from the [UCI dataset page](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones). Save it alongside the notebook as `human+activity+recognition+using+smartphones.zip`. The complete submission archive already includes this ZIP.
3. Open Jupyter Notebook in this directory (`jupyter notebook`), open `ECE 5415 Final Project.ipynb`, and select Restart Kernel and Run All Cells. The notebook extracts the nested ZIP, trains all three models, generates figures and saves CSVs to `project_results/`.

## Reported results

| Features | Accuracy | Macro-F1 |
|---|---:|---:|
| Time domain | 58.04% | 59.14% |
| Frequency domain | 78.15% | 77.79% |
| Combined | 86.88% | 86.53% |

The included CSVs and saved notebook outputs are from the original experiment. Small differences may occur with different software versions.

## Dataset

UCI Human Activity Recognition Using Smartphones, DOI: https://doi.org/10.24432/C54S4K.

The original 21-participant training and 9-participant test split is preserved.
