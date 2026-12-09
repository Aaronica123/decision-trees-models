I have created two models each aiming to solve a third year model i started out and improve it. The goal was to create a odel that can identify the trend a student is going at however i opte dto try out simple by starting with  regression and classification finding the gpa of the student and their grades respectively.

The models used  shared data in the data folder called cleaned_data.csv.

The models demonstrate decision trees especially using random forest and gradient boosting classfier.
The first regression problem was solved by RandomForestRegressor model which performed well getiing a 98% score on testing data and 93% on training data without any paramter configurations.
The lables passed were
labels[['study_hours','attendance_percentage','internet_access','extra_activities']]
Further adjustments were unnecessary as my objective was attained with generalization being prioritized.

The secon classification problem was solved using two models randomforestclassifier and gradientboostingclasssifer.
The first model using random forest without parameetr gave 98% accuracy on train and 78% on test data this was a diagnosis for overfitting and so i adjusted various paraamters such as max_depth, min_samples_leaf, n_estimators and eventually found an optimized 73% train accuracy and 63% test accuracy. The results were lower than the previous but the overfiting was reduced despite that.

The second model using gradient boost without parameter gave different results with teh random forest and 68% accuracy on train data and 66% accuracy on test data a diagnosis of model undercomplexity and underfitting. To adjust i modified teh paramters mentioned in random forest and cam to a near 93% train accuracy and 74% test accuracy.

The two models were preferable as alternatives like logistic regression gave poor results of 45% on train accuracy and 43% on test accuracy.