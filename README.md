# Data mining and machine learning assignments

Four assignment notebooks from CAP 6673 (Data Mining and Machine Learning), written in Google Colab in spring 2024. This was coursework for Florida Atlantic University's MS in Artificial Intelligence. The course project is in a separate repository, `dm-ml-course-project`.

## Notebooks

| Notebook | Problem | Method | Result in the saved run |
|---|---|---|---|
| `01_eda_text_statistics_clustering.ipynb` | Explore the Boston housing data, compare positive and negative reviews, cluster iris | pandas/seaborn plots and correlations; word counts and frequencies; K-means and DBSCAN | `Rm` is the feature most positively correlated with `Medv`, `Lstat` the most negative. Positive reviews average 271.6 words, negative 201.9. K-means fits iris better than DBSCAN. |
| `02_decision_tree_svm_housing.ipynb` | Predict whether a house is worth more than 230k | Decision tree and linear SVM, 80/20 split | Decision tree 0.8235 accuracy, SVM 0.9020 |
| `03_regression_and_neural_networks.ipynb` | Heart-failure mortality regression; decision boundaries on two-moons; face classification on Olivetti faces | Linear and ridge regression; multi-layer perceptrons of different sizes | Linear and ridge both reach R² of about 0.265. On Olivetti, one hidden layer of 500 nodes gives 0.98 cross-validated accuracy, against 0.59 for 10 nodes. |
| `04_alzheimers_mri_classification.ipynb` | Classify Alzheimer's stage from MRI slices (4 classes) | A dense network and a CNN in Keras with augmentation and class weights | CNN 0.49 test accuracy, dense network 0.34 (it predicts a single class) |

The numbers are the ones printed in the saved notebooks. The last two results are weak, and the notebooks' own discussion sections say why.

## How to run

```
pip install -r requirements.txt
jupyter notebook notebooks/
```

The notebooks were written for Colab and read data from Google Drive paths such as `/content/drive/MyDrive/Colab Notebooks/data/`. Change those paths to wherever you put the data. Notebook 4 downloads its data with the Kaggle API and asks you to upload your own `kaggle.json`.

## Data

No datasets are included. You need:

- Notebooks 1 and 2: the Boston housing table (`housing.header.txt` and a binarised version), a 100-review sentiment sample (`review100.csv`) and `iris.csv`. The housing and review files were distributed through the course.
- Notebook 3: the heart failure clinical records dataset (`heart_failure_clinical_records_dataset.csv`), and the Olivetti faces arrays (`olivetti_faces.npy`, `olivetti_faces_target.npy`).
- Notebook 4: the Kaggle dataset `tourist55/alzheimers-dataset-4-class-of-images`.

## Provenance

- Notebooks 1 and 3 are the notebooks as submitted, with outputs.
- Notebook 2 holds the code and printed results from the notebook in my Colab; its code matches the page saved at submission, and the decision-tree figure is the one in the submitted PDF.
- Notebook 4 was rebuilt from the HTML export that was submitted. Its code cells and discussion text match the original Colab notebook, and the outputs are the ones in the submitted export.
- Longer assignment prompt text has been replaced with short headings; some short task statements remain as code comments and as headings above written answers. Figures that only displayed images from third-party datasets (MRI samples, Olivetti faces) and long training logs were removed.
- In notebook 3, questions 3 and 4 were revisions of starter notebooks provided by the course. About 10 of the 72 code lines in question 4 are unchanged from the starter. The face-recognition starter adapted code from a public Kaggle notebook (`serkanpeldek/face-recognition-on-olivetti-dataset`), as the first code cell of that section notes.

## Licence

MIT, see `LICENSE`. The licence covers my own code and writing, not the datasets or the starter code noted above.
