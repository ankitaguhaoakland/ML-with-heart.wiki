Welcome to the ML-with-heart wiki!

## Training Data:
* The file "train_csv" already contains all the patient related information from which the prediction models are needed to build. 
* It has 180 unique Patient information across which the file "train_labels" contain the data to understand the presence of heart disease in patient or not. 
* The file "test_csv" is the separate Patient information data that needs to be tested once the Prediction Models are build on the "train_csv" file. 
* Therefore no point of clubbing the two at this point of time.

## Quantitative Variables:
1. resting_blood_pressure
2. num_major_vessels
3. age
4. max_heart_rate_achieved
5. oldpeak_eq_st_depression
6. serum_cholesterol_mg_per_dl

## Categorical/Binary Variables:
1. heart_disease_present; 0: Absent 1: Present
2. exercise_induced_angina; 0: False, 1: True
3. thal; normal, fixed_defect, reversible_defect
4. chest_pain_type; 1,2,3,4
5. fasting_blood_sugar_gt_120_mg_per_dl
6. sex; 0:Female, 1:Male

## Models
* First fit the train data and try to split the dataset into train and test dataset.
* Use cross-validation to test the train-test split randomly, and next check on the test data values.

## Models Used and Ran Successfuly so far:
**1. Logistic Regression**
- Feature Selection and Cross Validation
- 10 Fold Cross Validation
- Grid Search and Cross Validation