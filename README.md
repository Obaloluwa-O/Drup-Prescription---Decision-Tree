From Symptoms to Solutions: Predicting the Right Drug with Machine Learning

In healthcare, prescribing the right drug for a patient isn’t just a choice, it can be life-changing. I recently worked on a project that uses Decision Tree Classification to predict which medication (Drug A, B, C, X, or Y) a patient might respond to, based on their health profile.

The dataset included patient features such as Age, Sex, Blood Pressure, and Cholesterol levels, and the target variable was the drug each patient was prescribed.

My approach:
>>Explored and understood the dataset using descriptive statistics.
>>Noticed most features were categorical, so I applied Label Encoding to make them machine-readable.
>>Split the dataset into training (70%) and testing (30%).
>>Built a Decision Tree Classifier to model the relationships.
>>Evaluated performance using accuracy and cross-validation.

Results:
 The model achieved an accuracy score of 0.90 and a cross-validation score of 0.89, showing that it generalizes well to unseen data.

Key takeaway:
 This project gave me a deeper understanding of how machine learning can support medical decision-making. While models like this won’t replace doctors, they can assist in providing data-driven recommendations, improving efficiency, and guiding better outcomes.
