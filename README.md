📊 Sampling Assignment – Results & Analysis
🧪 Methodology
Dataset Preparation

The given credit card dataset was initially highly imbalanced, with the majority of transactions belonging to the non-fraud class. To avoid biased learning, the dataset was first converted into a balanced dataset using resampling techniques.

After balancing:

Features (X) and target (Class) were separated

Five different random samples were created from the balanced dataset

Each sample was then processed using a distinct sampling technique

Sampling Techniques Applied

The following five sampling techniques were used:

Sampling Code	Technique
Sampling1	Random Over Sampling
Sampling2	Random Under Sampling
Sampling3	SMOTE
Sampling4	SMOTETomek
Sampling5	ADASYN

Each technique was applied independently to ensure fair comparison.

Machine Learning Models Used

Five different machine learning models were trained on the resampled datasets:

Model Code	Model Name
M1	Logistic Regression
M2	Decision Tree
M3	Random Forest
M4	Naive Bayes
M5	Support Vector Machine (SVM)

A 70:30 train–test split was used, and accuracy was chosen as the evaluation metric.

📈 Results
🔹 Accuracy Comparison Table
Model \ Sampling	Sampling1<br>(Over)	Sampling2<br>(Under)	Sampling3<br>(SMOTE)	Sampling4<br>(SMOTETomek)	Sampling5<br>(ADASYN)
M1_LogisticRegression	93.55	91.01	93.75	93.68	90.72
M2_DecisionTree	96.77	100.00	98.96	97.89	96.91
M3_RandomForest	98.92	100.00	100.00	100.00	98.97
M4_NaiveBayes	81.72	76.40	72.92	61.05	67.01
M5_SVM	73.12	67.42	61.46	71.58	69.07
📊 Result Graph (Interpretation)

A bar graph / heatmap representation of the above table highlights the following trends:

Tree-based models (Decision Tree & Random Forest) perform exceptionally well across most sampling techniques.

Random Forest achieves 100% accuracy with multiple sampling strategies, showing strong robustness.

Logistic Regression performs consistently well with over-sampling and SMOTE-based methods.

Naive Bayes shows a noticeable drop in accuracy with complex synthetic sampling methods.

SVM performs best with Random Over Sampling but struggles with SMOTE-based techniques.

🏆 Best Sampling Technique per Model
Model	Best Sampling Technique	Accuracy
Logistic Regression	SMOTE	93.75%
Decision Tree	Random Under Sampling	100%
Random Forest	Under / SMOTE / SMOTETomek	100%
Naive Bayes	Random Over Sampling	81.72%
SVM	Random Over Sampling	73.12%
📌 Observations & Discussion

Random Forest is the most stable and high-performing model across different sampling techniques.

Random Under Sampling, although simple, performs surprisingly well for Decision Trees and Random Forest.

Synthetic sampling techniques (SMOTE, ADASYN) improve linear models but may degrade probabilistic models like Naive Bayes.

No single sampling method is universally optimal; effectiveness depends on the underlying model.

✅ Conclusion

This experiment demonstrates that:

Sampling strategy significantly influences model performance on imbalanced datasets

Tree-based ensemble models are more resilient to sampling variations

Careful selection of both model and sampling technique is necessary for optimal results

The study confirms the importance of experimenting with multiple sampling approaches before final model selection in real-world fraud detection problems.
