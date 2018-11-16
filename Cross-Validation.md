# Follow the k-fold cross-validation method using the scikit package:
# https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.KFold.html
# The Cross Validation estimate is calculated by averaging the MSE of all trials
# Practice rule of k = 5 or k = 10

## class sklearn.model_selection.KFold(n_splits=’warn’, shuffle=False, random_state=None)

# with:
# n_splits = 5/10
# shuffle = True
# random_state = 30 #Seed for random selection so that the results are reproductible