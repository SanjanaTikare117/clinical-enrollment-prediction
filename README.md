This file contains instruction on how to run the notebooks. The notebooks can be separated into two categories- 

(a) Feature Engineering (optional):
-----------------------------------
   (i) `1. usecase-2_medcpt_embeddings.ipynb` contains the code to merge the excel file with text files and then use MedCPT-QUERY-ENCODER to create latent embeddings from the textual features such as study title as mentioned in the report.

   (ii) `2. merged-medcpt_data.ipynb` contains the code to merge the latent embeddings created using MedCPT-QUERY-ENCODER.

   (iii) `3. final-data-usecase2-train.ipynb` contains the code to merge the embeddings as well as do feature engineering on the train data.

   (iv) `4. final-data-usecase2_test.ipynb` contains the code to merge the embeddings as well as do feature engineering on the test data.

   (v) `5. usecase2-morecategorical-features.ipynb` is used to create more features using Tf-idf vectorizer.

   (vi) `6. usecase-2-add-additional-features.ipynb` is used to merge those new features with the train and test data.

   (vii) `7. usecase2-one_hot_country.ipynb` is used to create one hot encoding of countries as present in the `facilities.txt` file.

   (viii) `8. usecase2_concatenation_visualization.ipynb` is used to create plots for the report.


This section is optional as you can download the final train and test data from this kaggle repository (https://www.kaggle.com/datasets/basu1999/final-selected-20) and the one hot encodings from here - https://www.kaggle.com/datasets/dracomalfoy2024/agg-facilities-dataset.


Before going to the next section:

1) Just download the data from the given repositories.

2) Create a new folder named `DATASET`.

3) Unzip the downloaded zip files in the new folder named `DATASET`.

(b) Model Training and Evaluation: 
---------------------------------

    (i) `9. xgb_final_model_training.ipynb` This notebook is used to train an XGBoost model, evaluate its performance and to make predictions on the test set and perform feature explaination using SHAP score. It is also used to create the submission file containing predictions named `final_submission.csv`.

    (ii) `final_submission.csv` contains the nct_id of the studies in the test set along with corresponding model predictions.


# Clinical Trial Enrollment Duration Prediction

Predicting enrollment duration for clinical studies using XGBoost + SHAP explainability.

## Highlights
- medCPT biomedical embeddings for textual features
- SHAP analysis for model explainability  
- MAE: 11.46 | RMSE: 15.29
- Features: trial phase, funder type, enrollment count, study design

## Tech Stack
XGBoost, SHAP, scikit-learn, medCPT, TF-IDF, pandas
**IMPORTANT**: Do not that all of the notebooks in the `Feature Engineering` section is run on kaggle on the `TPU VM V3-8` because of high memory requirements. The notebooks may crash if you don't have enough RAM in your system. Also, The model was trained in a Sagemaker-Studio Jupyterlab space running ml.g4dn.16xlarge instance.

