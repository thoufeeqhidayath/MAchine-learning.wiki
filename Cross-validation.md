**Cross-validation** is primarily used in applied machine learning to estimate the skill of a machine learning model on **unseen data**. That is, to use a limited sample in order to estimate how the model is expected to perform in general when used to make predictions on data not used during the training of the model.

def cross_valid(model,train,features,target,cv=3):
    results = cross_val_predict(model, train[features], train[target], method="predict_proba",cv=cv)
    return metric(train[target],results)

models = [GradientBoostingClassifier(), LogisticRegression(), 
              RandomForestClassifier(), AdaBoostClassifier()
             ]

for i in models:
    model = i
    error = cross_valid(model,dataset,features,target,cv=10)
    print(str(model).split("(")[0], error)


LGBMClassifier 0.1614617219167179
XGBClassifier 0.15135431579699563
GradientBoostingClassifier 0.19288880185032714
LogisticRegression 0.36364542223702856
RandomForestClassifier 0.1988283464155193
AdaBoostClassifier 1.3349991672743202

XGB have less error rated




