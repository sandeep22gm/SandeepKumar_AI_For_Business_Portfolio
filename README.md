**Applied AI for Business and Technology** <br>
**Sandeep Kumar** <br>

**Reflection Section** <br>

Across the seven modules, I learned that a model is only as trustworthy as its preparation and evaluation. In Module 1, the housing project showed me that a single split can mislead, since a decision tree's ten cross-validation scores ranged from about $63,600 to $69,500, while a random forest's average error was about $46,900. Module 2 taught me that accuracy alone can mislead: a classifier that always predicts "not a 5" scores about 91% on MNIST, and pushing precision to 90% dropped recall to 48%. In Module 3, an unscaled LinearSVC never converged on the Wine data, but a scaled, tuned SVC reached 97.8% test accuracy. Module 4 showed that limiting tree depth and leaf count gave 86% accuracy on noisy data, and an ensemble of 1,000 small trees lifted accuracy to 87.3%. Module 5 showed that PCA does not automatically speed up training, making an SGD classifier about 5.5 times faster but a random forest about 3.7 times slower. In Module 6, I built perceptrons, MLPs, and Keras models, and my best MNIST model reached 97.7% test accuracy. Module 7 brought these ideas together in a spam classifier with 98.3% test accuracy, though its spam recall of 0.88 means about one spam message in eight still got through.

My skills fall into a few groups. For data preprocessing, I built ColumnTransformer pipelines that impute missing values, create ratio features and k-means location features, log-transform skewed counts, scale features, and one-hot encode categories. I also scaled pixels, vectorized text, made stratified splits, and reduced dimensions with PCA. For modeling, I compared linear models, SVMs, trees, forests, and neural networks using cross-validation and metrics such as RMSE, precision, recall, and ROC AUC, then tuned them with GridSearchCV, RandomizedSearchCV, and Keras Tuner, adding early stopping and a learning-rate test. For visualization, I made maps, scatter plots, decision boundaries, learning curves, confusion-matrix heatmaps, ROC and precision-recall curves, t-SNE plots with digit images, TensorBoard dashboards, and an interactive classifier with ipywidgets. I also learned to work through library changes, such as the LinearSVC convergence warning and Keras 3's new save formats, and to design experiments by timing each model, changing one factor at a time, and keeping the test set out of tuning.

These projects prepare me for real ML work in a few ways. The cost of mistakes should drive the metric: a spam filter that flags a real message makes a different error than one that misses spam, so the threshold should follow the business need. Real work also means benchmarking rather than assuming, because PCA sped up one model and slowed down another, and the forest cut the tree's error by about 29% but took about 5 minutes per run. Good evaluation habits guard against false confidence: keeping preprocessing inside cross-validation pipelines prevents data leakage, and the gap between 99.3% cross-validation and 97.8% test accuracy showed how tuning can overfit validation folds. Data quality matters too, since the $500,000 cap means the model cannot learn higher prices, and before pricing with it I would need to decide how to treat capped districts. Pipelines, random seeds, logged runs, and saved models also make results easier to reproduce and hand off, and explainability matters because a bank or regulator can follow a decision tree more easily than a neural network. Still, these were benchmark datasets, and the housing data dates from the 1990 census, so my next step is an end-to-end project on newer, messier data that includes deployment and monitoring.

**AI Statement** <br>
Throughout these projects, I used generative AI mainly as a tutor and debugging partner. It helped me understand concepts, fix code errors and warnings, format plots, and structure my code, and it also drafted some code and written explanations. I reviewed what it produced before using it, and I ran the experiments myself, interpreted the results, and checked the explanations against my own understanding.

**Projects completed in this course:** <br>
Project 1 Chapter 1: Machine Learning Review<br>
Project 2 Chapter 3: Classification<br>
Project 3 Chapter 5: Support Vector Machines<br>
Project 4 Chapter 6: Decision Trees<br>
Project 5 Chapter 8: Dimensionality Reduction<br>
Project 6 Chapter 10: Artificial Neural Networks<br>
Project 7 Chapter 16: Natural Language Processing<br>

**Link to the Project Notebooks:** <br>
https://drive.google.com/drive/folders/1tzsnOq9kJDmaPhQ3zFLyPRNCQ_OYFmYr?usp=drive_link
