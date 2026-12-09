**The files in this repository include:**
- final_modified_version.csv: Shows all changes made to the original CSV file (see below) after data cleaning, preparing for machine learning and building the neural network
- group_target_summaries.csv: Summarizes the recapture data by prior sighting history, timing, and geographic location
- model_metrics.csv: Summarizes how well the final model performs at predicting recapture status on unseen data (see the notebook) 
- NECWA Mt Captures 2019-Present - Master Sheet: The original dataset that this whole experiment was inspired by
- permutation_importance.csv: Reveals how well each feature helps to "predict" recapture status based on the drop in AUC score when its labels are permuted (see the notebook)
- Program5NeuralNetworks.ipynb: This notebook explains how to:
  	1. Perform data cleaning and prepare the dataset for machine learning
	2. Construct a neural network using the PyTorch module
	3. Assess the model's metrics (i.e., ability to predict recapture status)
	4. Determine what specific features best predict recapture status
