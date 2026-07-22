Было испытано несколько способов оценки модели: 
1. train-test + baseline модель RF
2. cross-validation: RF; LogReg
3. hyperparameter tuning: gridsearch, randomsearch - снова на RF модели
Результат: baseline RF показала наилучший результат 0.85, но это обусловлено переобучением. CV показал accuracy = 0.81+-0.027
Ситуация стала лучше при использовании grid search, это дало 0.84 accuracy.
